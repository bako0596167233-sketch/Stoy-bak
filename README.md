"""
Messagerie - Exemple minimal en Flask
Fichier: messagerie_flask_app.py
But: c'est un squelette complet — pas un produit fini. Il montre les modèles, règles métiers (1 numéro=3 comptes, google=1 compte), amis, blocage, stories (max 20), admin global story view, marketplace avec commission, endpoints pour pub/payments placeholders.

Pour lancer:
- pip install flask flask_sqlalchemy flask_login
- python messagerie_flask_app.py

Note: pour Google OAuth, PayPal, WebRTC, en production il faut intégrer les SDKs réels et configurer HTTPS.
"""
from flask import Flask, request, jsonify, session, redirect, url_for, abort
from flask_sqlalchemy import SQLAlchemy
from flask_login import LoginManager, login_user, logout_user, current_user, login_required, UserMixin
from datetime import datetime
import os

app = Flask(__name__)
app.config['SECRET_KEY'] = os.environ.get('SECRET_KEY', 'dev-secret')
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///messagerie.db'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False

db = SQLAlchemy(app)
login_manager = LoginManager(app)

# ----------------
# Models
# ----------------

class User(db.Model, UserMixin):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(80), unique=True, nullable=False)
    phone = db.Column(db.String(30), index=True)
    google_id = db.Column(db.String(200), unique=True, index=True)
    password = db.Column(db.String(200))  # pour simplifier: stocké en clair ici -> EN PRODUCTION: hasher
    is_admin = db.Column(db.Boolean, default=False)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)

    def to_dict(self):
        return {
            'id': self.id,
            'username': self.username,
            'phone': self.phone,
            'google_id': self.google_id,
            'is_admin': self.is_admin
        }

class PhoneRegistration(db.Model):
    """Pour stocker OTP / vérif (mocked)."""
    id = db.Column(db.Integer, primary_key=True)
    phone = db.Column(db.String(30), index=True)
    otp = db.Column(db.String(10))
    created_at = db.Column(db.DateTime, default=datetime.utcnow)

class FriendRequest(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    from_id = db.Column(db.Integer, db.ForeignKey('user.id'))
    to_id = db.Column(db.Integer, db.ForeignKey('user.id'))
    status = db.Column(db.String(20), default='pending')  # pending, accepted, rejected
    created_at = db.Column(db.DateTime, default=datetime.utcnow)

class Friendship(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    user_a = db.Column(db.Integer, db.ForeignKey('user.id'))
    user_b = db.Column(db.Integer, db.ForeignKey('user.id'))
    created_at = db.Column(db.DateTime, default=datetime.utcnow)

class Block(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    blocker_id = db.Column(db.Integer, db.ForeignKey('user.id'))
    blocked_id = db.Column(db.Integer, db.ForeignKey('user.id'))
    created_at = db.Column(db.DateTime, default=datetime.utcnow)

class Story(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    user_id = db.Column(db.Integer, db.ForeignKey('user.id'))
    content = db.Column(db.Text)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)

class Group(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(120))
    owner_id = db.Column(db.Integer, db.ForeignKey('user.id'))

class Channel(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(120))
    owner_id = db.Column(db.Integer, db.ForeignKey('user.id'))

class MarketplaceItem(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    seller_id = db.Column(db.Integer, db.ForeignKey('user.id'))
    title = db.Column(db.String(200))
    description = db.Column(db.Text)
    price_cents = db.Column(db.Integer)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)

class Transaction(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    buyer_id = db.Column(db.Integer, db.ForeignKey('user.id'))
    item_id = db.Column(db.Integer, db.ForeignKey('marketplace_item.id'))
    amount_cents = db.Column(db.Integer)
    commission_cents = db.Column(db.Integer)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)

# ----------------
# Helpers
# ----------------

@login_manager.user_loader
def load_user(user_id):
    return User.query.get(int(user_id))

def phone_accounts_count(phone):
    return User.query.filter_by(phone=phone).count()

def are_friends(a_id, b_id):
    return Friendship.query.filter(((Friendship.user_a==a_id)&(Friendship.user_b==b_id))|
                                   ((Friendship.user_a==b_id)&(Friendship.user_b==a_id))).first() is not None

def is_blocked(a_id, b_id):
    # true if a blocked b or b blocked a
    return Block.query.filter(((Block.blocker_id==a_id)&(Block.blocked_id==b_id))|
                               ((Block.blocker_id==b_id)&(Block.blocked_id==a_id))).first() is not None

# ----------------
# Routes API (JSON)
# ----------------

@app.route('/init-db')
def init_db():
    db.create_all()
    # create admin user if not exists
    if not User.query.filter_by(username='admin').first():
        admin = User(username='admin', password='admin', is_admin=True)
        db.session.add(admin)
        db.session.commit()
    return 'DB initialized'

# 1) Inscription via téléphone (OTP mocked)
@app.route('/register/phone', methods=['POST'])
def register_phone():
    data = request.json or {}
    phone = data.get('phone')
    username = data.get('username')
    if not phone or not username:
        return jsonify({'error':'phone and username required'}), 400
    # check limit: 1 numéro = max 3 comptes
    if phone_accounts_count(phone) >= 3:
        return jsonify({'error':'Ce numéro a déjà 3 comptes enregistrés.'}), 400
    # mock send OTP
    otp = '123456'  # en prod: générer aléatoire et envoyer par SMS via un provider (Twilio, Africa's Talking...)
    pr = PhoneRegistration(phone=phone, otp=otp)
    db.session.add(pr)
    db.session.commit()
    return jsonify({'ok':True, 'message':'OTP envoyé (mock). Utilisez /register/phone/verify pour vérifier.', 'otp': otp})

@app.route('/register/phone/verify', methods=['POST'])
def register_phone_verify():
    data = request.json or {}
    phone = data.get('phone')
    otp = data.get('otp')
    username = data.get('username')
    password = data.get('password', '')
    if not phone or not otp or not username:
        return jsonify({'error':'phone, otp, username required'}), 400
    pr = PhoneRegistration.query.filter_by(phone=phone, otp=otp).order_by(PhoneRegistration.created_at.desc()).first()
    if not pr:
        return jsonify({'error':'OTP invalide ou expiré'}), 400
    # create user
    if phone_accounts_count(phone) >= 3:
        return jsonify({'error':'Limite atteinte.'}), 400
    if User.query.filter_by(username=username).first():
        return jsonify({'error':'username déjà pris'}), 400
    u = User(username=username, phone=phone, password=password)
    db.session.add(u)
    db.session.commit()
    login_user(u)
    return jsonify({'ok':True, 'user': u.to_dict()})

# 2) Inscription via Google (mock)
@app.route('/register/google', methods=['POST'])
def register_google():
    data = request.json or {}
    google_id = data.get('google_id')
    username = data.get('username')
    if not google_id or not username:
        return jsonify({'error':'google_id and username required'}), 400
    # enforce 1 google_id -> 1 account
    if User.query.filter_by(google_id=google_id).first():
        return jsonify({'error':'Ce compte Google est déjà utilisé.'}), 400
    if User.query.filter_by(username=username).first():
        return jsonify({'error':'username déjà pris'}), 400
    u = User(username=username, google_id=google_id)
    db.session.add(u)
    db.session.commit()
    login_user(u)
    return jsonify({'ok':True, 'user':u.to_dict()})

# Login (simple)
@app.route('/login', methods=['POST'])
def login():
    data = request.json or {}
    username = data.get('username')
    password = data.get('password')
    u = User.query.filter_by(username=username).first()
    if not u or u.password != password:
        return jsonify({'error':'invalid credentials'}), 400
    login_user(u)
    return jsonify({'ok':True, 'user':u.to_dict()})

@app.route('/logout')
@login_required
def logout():
    logout_user()
    return jsonify({'ok':True})

# Friend requests
@app.route('/friend/request', methods=['POST'])
@login_required
def send_friend_request():
    to_id = request.json.get('to_id')
    if not to_id:
        return jsonify({'error':'to_id required'}), 400
    if is_blocked(current_user.id, to_id):
        return jsonify({'error':'action blocked'}), 403
    if are_friends(current_user.id, to_id):
        return jsonify({'error':'already friends'}), 400
    fr = FriendRequest(from_id=current_user.id, to_id=to_id)
    db.session.add(fr)
    db.session.commit()
    return jsonify({'ok':True, 'request_id':fr.id})

@app.route('/friend/respond', methods=['POST'])
@login_required
def respond_friend_request():
    req_id = request.json.get('request_id')
    accept = request.json.get('accept')
    fr = FriendRequest.query.get(req_id)
    if not fr or fr.to_id != current_user.id:
        return jsonify({'error':'not found or not allowed'}), 404
    if accept:
        fr.status = 'accepted'
        f = Friendship(user_a=fr.from_id, user_b=fr.to_id)
        db.session.add(f)
        db.session.commit()
        return jsonify({'ok':True, 'friends':True})
    else:
        fr.status = 'rejected'
        db.session.commit()
        return jsonify({'ok':True, 'rejected':True})

# Blocking
@app.route('/block', methods=['POST'])
@login_required
def block_user():
    blocked_id = request.json.get('blocked_id')
    if not blocked_id:
        return jsonify({'error':'blocked_id required'}), 400
    if Block.query.filter_by(blocker_id=current_user.id, blocked_id=blocked_id).first():
        return jsonify({'error':'déjà bloqué'}), 400
    b = Block(blocker_id=current_user.id, blocked_id=blocked_id)
    db.session.add(b)
    db.session.commit()
    return jsonify({'ok':True})

# Stories
@app.route('/story', methods=['POST'])
@login_required
def post_story():
    content = request.json.get('content')
    if not content:
        return jsonify({'error':'content required'}), 400
    count = Story.query.filter_by(user_id=current_user.id).count()
    if count >= 20:
        return jsonify({'error':'Limite de 20 stories atteinte'}), 400
    s = Story(user_id=current_user.id, content=content)
    db.session.add(s)
    db.session.commit()
    return jsonify({'ok':True, 'story_id':s.id})

@app.route('/stories/<int:user_id>')
@login_required
def view_stories(user_id):
    # admin sees all stories
    if current_user.is_admin:
        stories = Story.query.order_by(Story.created_at.desc()).all()
        return jsonify({'stories':[{'id':st.id,'user_id':st.user_id,'content':st.content} for st in stories]})
    # only friends can see stories of user_id
    if user_id != current_user.id and not are_friends(current_user.id, user_id):
        return jsonify({'error':'seulement amis peuvent voir les stories'}), 403
    stories = Story.query.filter_by(user_id=user_id).order_by(Story.created_at.desc()).all()
    return jsonify({'stories':[{'id':st.id,'user_id':st.user_id,'content':st.content} for st in stories]})

# Admin: block anything (user, group, channel, story)
@app.route('/admin/block', methods=['POST'])
@login_required
def admin_block():
    if not current_user.is_admin:
        return jsonify({'error':'not allowed'}), 403
    target_type = request.json.get('type')  # 'user','story','group','channel'
    target_id = request.json.get('id')
    if target_type == 'user':
        u = User.query.get(target_id)
        if not u: return jsonify({'error':'not found'}),404
        # simple: delete user (in production: soft-delete)
        db.session.delete(u)
        db.session.commit()
        return jsonify({'ok':True})
    elif target_type == 'story':
        s = Story.query.get(target_id)
        if not s: return jsonify({'error':'not found'}),404
        db.session.delete(s)
        db.session.commit()
        return jsonify({'ok':True})
    # groups/channels simple placeholder
    elif target_type in ('group','channel'):
        # for demo: just return ok
        return jsonify({'ok':True, 'note':'implement deletion of groups/channels in production'})
    return jsonify({'error':'unknown type'}), 400

# Marketplace
@app.route('/marketplace/item', methods=['POST'])
@login_required
def create_item():
    data = request.json or {}
    title = data.get('title')
    description = data.get('description')
    price_cents = int(data.get('price_cents',0))
    if not title or price_cents<=0:
        return jsonify({'error':'title and price_cents required'}), 400
    it = MarketplaceItem(seller_id=current_user.id, title=title, description=description, price_cents=price_cents)
    db.session.add(it)
    db.session.commit()
    return jsonify({'ok':True,'item_id':it.id})

@app.route('/marketplace/buy', methods=['POST'])
@login_required
def buy_item():
    item_id = request.json.get('item_id')
    payment_method = request.json.get('payment_method')  # 'paypal' or 'mobile_money' (mocked)
    item = MarketplaceItem.query.get(item_id)
    if not item:
        return jsonify({'error':'item not found'}), 404
    # compute commission: 5-10% configurable; here we take 7% as example
    commission_pct = 0.07
    commission = int(item.price_cents * commission_pct)
    # In production: redirect to real payment gateway, handle webhooks
    t = Transaction(buyer_id=current_user.id, item_id=item.id, amount_cents=item.price_cents, commission_cents=commission)
    db.session.add(t)
    db.session.commit()
    return jsonify({'ok':True, 'transaction_id':t.id, 'amount_cents':t.amount_cents, 'commission_cents':commission, 'note':'Payment gateway not integrated in demo'})

# Simple endpoints for listing
@app.route('/users')
def list_users():
    users = User.query.all()
    return jsonify({'users':[u.to_dict() for u in users]})

@app.route('/items')
def list_items():
    items = MarketplaceItem.query.order_by(MarketplaceItem.created_at.desc()).all()
    return jsonify({'items':[{'id':it.id,'title':it.title,'price_cents':it.price_cents,'seller_id':it.seller_id} for it in items]})

# Placeholder for calling (WebRTC)
@app.route('/call/start', methods=['POST'])
@login_required
def start_call():
    to_id = request.json.get('to_id')
    if not to_id:
        return jsonify({'error':'to_id required'}), 400
    if not are_friends(current_user.id, to_id):
        return jsonify({'error':'must be friends to call'}), 403
    if is_blocked(current_user.id, to_id):
        return jsonify({'error':'blocked'}), 403
    # In production: signal via WebSocket / signaling server + STUN/TURN for WebRTC
    return jsonify({'ok':True, 'note':'Start WebRTC signaling here (not implemented in demo)'})

# Ads placeholder: in templates you would embed AdSense / Audience Network
@app.route('/ads/info')
def ads_info():
    return jsonify({'note':'Integrate Google AdSense or Facebook Audience Network in front-end. Display discreet banners or native ads; use frequency capping and non-intrusive positions like feed or story list.'})

# Run
if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0')
