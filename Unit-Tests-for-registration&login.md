# test_auth.py – Açıklamalı Test Dosyası

Aşağıdaki kod, Flask auth (register & login) süreçlerini test eder.  


---

```python
# Import'lar:
# app → Flask uygulaması
# db → SQLAlchemy instance
# User → Kullanıcı modeli
# bcrypt → Password hashing aracı
from app import app, db, User, bcrypt

import pytest
from jinja2 import DictLoader


# FIXTURE: Her testten önce temiz bir test ortamı oluşturur.

@pytest.fixture
def client():
    # Flask'ı test moduna alma
    app.config["TESTING"] = True
    
    # RAM’de çalışan, her testte sıfırdan kurulan database
    app.config["SQLALCHEMY_DATABASE_URI"] = "sqlite:///:memory:"
    
    # Minimal template’ler — HTML dosyası gereksinimini ortadan kaldırır
    app.jinja_loader = DictLoader({
        "login.html": "{% if error %}{{ error }}{% else %}login page{% endif %}",
        "register.html": "register page",
        "main.html": "main page"
    })

    # Test client açılıyor
    with app.test_client() as client:
        # App context açılıyor → DB işlemleri yapılabilir
        with app.app_context():
            db.create_all()  # Clean DB

        # Test fonksiyonuna control veriyoruz
        yield client

        # Test sonrası cleanup
        with app.app_context():
            db.session.remove()
            db.drop_all()


# HELPER FONKSİYON: DB’ye hızlıca user eklemek için
def create_user(email="alice@example.com", password="secret"):
    # Password hash’leniyor
    pw_hash = bcrypt.generate_password_hash(password).decode("utf-8")
    
    # User objesi yaratılıp DB’ye ekleniyor
    user = User(email=email, password_hash=pw_hash)
    db.session.add(user)
    db.session.commit()
    return user


# TEST 1 — Register başarılı olduğunda login’e redirect edilir

def test_register_success_redirects_to_login(client):
    resp = client.post(
        "/register",
        data={
            "email": "new@example.com",
            "password": "abc123",
            "confirm_password": "abc123"
        },
        follow_redirects=False
    )
    
    # Başarılı register → redirect olmalı (302)
    assert resp.status_code == 302
    
    # Redirect edilen URL "/login" ile bitmeli
    assert resp.headers["Location"].endswith("/login")


# TEST 2 — Password mismatch hata mesajı göstermeli

def test_register_password_mismatch_shows_message(client):
    resp = client.post(
        "/register",
        data={
            "email": "x@example.com",
            "password": "a",
            "confirm_password": "b"
        }
    )
    
    # Yeni sayfa render edildi → 200
    assert resp.status_code == 200
    
    # Error mesajı gösteriliyor mu?
    assert b"Passwords do not match!" in resp.data


# TEST 3 — Duplicate email register hata mesajı verme

def test_register_existing_email_returns_message(client):
    # Önce DB'ye user ekleniyor → email dup@example.com artık kayıtlı
    with app.app_context():
        create_user(email="dup@example.com", password="pw")

    # Aynı email ile tekrar register denemesi
    resp = client.post(
        "/register",
        data={
            "email": "dup@example.com",
            "password": "pw2",
            "confirm_password": "pw2"
        }
    )
    
    # Render olur, redirect olmaz → 200
    assert resp.status_code == 200
    
    # Error mesajı dönüyor mu?
    assert b"Email is already registered." in resp.data


# TEST 4 — Login başarılı olursa index ("/") sayfasına redirect

def test_login_success_redirects_to_index(client):
    # Önce DB’ye login olabilir user ekliyoruz
    with app.app_context():
        create_user(email="login@example.com", password="mypw")

    # Doğru bilgilerle login denemesi
    resp = client.post(
        "/login",
        data={"email": "login@example.com", "password": "mypw"},
        follow_redirects=False
    )
    
    assert resp.status_code == 302
    assert resp.headers["Location"].endswith("/")


# TEST 5 — Yanlış password → error mesajı göstermeli

def test_login_incorrect_credentials_shows_error(client):
    # DB’de user var ama password doğru değil
    with app.app_context():
        create_user(email="who@example.com", password="rightpw")

    resp = client.post(
        "/login",
        data={"email": "who@example.com", "password": "wrongpw"}
    )
    
    # Sayfa yeniden render edilir → 200
    assert resp.status_code == 200
    
    # Error mesajı kontrolü
    assert b"Incorrect email or password." in resp.data
