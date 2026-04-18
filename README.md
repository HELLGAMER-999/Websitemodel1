# Websitemodel1
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Goyal Traders — Online Booking Store</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet"/>
<style>
:root {
  --gold: #C9A84C;
  --gold-light: #E8C97A;
  --gold-dark: #9A7A30;
  --cream: #FDF8EF;
  --dark: #1A1208;
  --dark2: #2C1F0A;
  --text: #3A2E1A;
  --text-light: #7A6A4A;
  --green: #2D7A4F;
  --green-light: #3DAA6A;
  --red: #C0392B;
  --white: #FFFFFF;
  --shadow: 0 4px 24px rgba(26,18,8,0.12);
  --shadow-lg: 0 12px 48px rgba(26,18,8,0.18);
  --radius: 14px;
  --radius-sm: 8px;
}
* { box-sizing: border-box; margin: 0; padding: 0; }
body {
  font-family: 'DM Sans', sans-serif;
  background: var(--cream);
  color: var(--text);
  min-height: 100vh;
}
/* ── TOPBAR ── */
#topbar {
  background: var(--dark);
  color: var(--gold-light);
  text-align: center;
  padding: 6px;
  font-size: 12px;
  letter-spacing: 1.5px;
  font-weight: 500;
}
/* ── NAVBAR ── */
nav {
  background: var(--white);
  box-shadow: 0 2px 16px rgba(26,18,8,0.08);
  position: sticky; top: 0; z-index: 100;
  display: flex; align-items: center; justify-content: space-between;
  padding: 0 24px; height: 64px;
}
.nav-brand { display: flex; align-items: center; gap: 10px; }
.nav-logo {
  width: 40px; height: 40px; border-radius: 50%;
  background: linear-gradient(135deg, var(--gold), var(--gold-dark));
  display: flex; align-items: center; justify-content: center;
  font-family: 'Playfair Display', serif; font-weight: 900;
  color: var(--white); font-size: 18px;
}
.nav-title {
  font-family: 'Playfair Display', serif;
  font-size: 20px; font-weight: 700; color: var(--dark);
}
.nav-title span { color: var(--gold); }
.nav-right { display: flex; align-items: center; gap: 12px; }
.nav-btn {
  background: none; border: none; cursor: pointer;
  font-family: 'DM Sans', sans-serif; font-size: 14px;
  color: var(--text); padding: 6px 12px; border-radius: 6px;
  display: flex; align-items: center; gap: 6px; transition: all .2s;
}
.nav-btn:hover { background: var(--cream); }
.cart-btn {
  background: var(--gold); color: var(--white); border: none;
  padding: 8px 18px; border-radius: 22px; cursor: pointer;
  font-family: 'DM Sans', sans-serif; font-size: 14px; font-weight: 600;
  display: flex; align-items: center; gap: 8px; transition: all .2s;
}
.cart-btn:hover { background: var(--gold-dark); transform: translateY(-1px); }
.cart-badge {
  background: var(--red); color: white; border-radius: 50%;
  width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;
  font-size: 11px; font-weight: 700;
}
.admin-btn {
  background: var(--dark); color: var(--gold-light); border: none;
  padding: 7px 14px; border-radius: 8px; cursor: pointer;
  font-size: 13px; font-weight: 500; display: flex; align-items: center; gap: 6px;
  transition: all .2s;
}
.admin-btn:hover { background: var(--dark2); }
/* ── HERO ── */
.hero {
  background: linear-gradient(135deg, var(--dark) 0%, var(--dark2) 60%, #3A2800 100%);
  color: var(--white); padding: 56px 24px 48px; text-align: center;
  position: relative; overflow: hidden;
}
.hero::before {
  content: ''; position: absolute; inset: 0;
  background: radial-gradient(ellipse at 70% 40%, rgba(201,168,76,0.15) 0%, transparent 60%);
}
.hero-eyebrow {
  font-size: 11px; letter-spacing: 3px; color: var(--gold-light);
  text-transform: uppercase; font-weight: 600; margin-bottom: 12px;
}
.hero h1 {
  font-family: 'Playfair Display', serif; font-size: clamp(28px, 6vw, 52px);
  font-weight: 900; line-height: 1.15; margin-bottom: 14px;
}
.hero h1 span { color: var(--gold); }
.hero p { color: rgba(255,255,255,0.65); font-size: 15px; max-width: 480px; margin: 0 auto 28px; }
.hero-search {
  display: flex; gap: 0; max-width: 520px; margin: 0 auto;
  background: var(--white); border-radius: 50px; overflow: hidden;
  box-shadow: var(--shadow-lg);
}
.hero-search input {
  flex: 1; border: none; outline: none; padding: 14px 20px;
  font-size: 14px; font-family: 'DM Sans', sans-serif;
  background: transparent; color: var(--dark);
}
.hero-search button {
  background: var(--gold); border: none; color: white; padding: 14px 24px;
  cursor: pointer; font-weight: 600; font-size: 14px;
  font-family: 'DM Sans', sans-serif; transition: .2s;
}
.hero-search button:hover { background: var(--gold-dark); }
/* ── FILTERS ── */
.filters-bar {
  background: var(--white); border-bottom: 1px solid #EDE8DF;
  padding: 12px 24px; display: flex; gap: 10px; overflow-x: auto;
  scrollbar-width: none;
}
.filters-bar::-webkit-scrollbar { display: none; }
.filter-chip {
  border: 1.5px solid #DDD4C2; background: none; border-radius: 20px;
  padding: 6px 16px; font-size: 13px; font-family: 'DM Sans', sans-serif;
  cursor: pointer; white-space: nowrap; color: var(--text-light);
  transition: all .2s; font-weight: 500;
}
.filter-chip.active, .filter-chip:hover {
  border-color: var(--gold); background: var(--gold); color: white;
}
/* ── MAIN CONTENT ── */
main { max-width: 1280px; margin: 0 auto; padding: 32px 20px; }
.section-header {
  display: flex; align-items: center; justify-content: space-between;
  margin-bottom: 24px;
}
.section-title {
  font-family: 'Playfair Display', serif; font-size: 24px; font-weight: 700;
}
.items-count { color: var(--text-light); font-size: 14px; }
/* ── PRODUCT GRID ── */
.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 20px;
}
.product-card {
  background: var(--white); border-radius: var(--radius);
  box-shadow: var(--shadow); overflow: hidden;
  transition: all .3s; cursor: pointer;
  border: 1.5px solid transparent;
}
.product-card:hover {
  transform: translateY(-4px); box-shadow: var(--shadow-lg);
  border-color: var(--gold-light);
}
.product-img-wrap {
  position: relative; height: 190px; background: #F5F0E8;
  overflow: hidden;
}
.product-img-wrap img {
  width: 100%; height: 100%; object-fit: cover; transition: .4s;
}
.product-card:hover .product-img-wrap img { transform: scale(1.06); }
.product-img-dots {
  position: absolute; bottom: 8px; left: 50%; transform: translateX(-50%);
  display: flex; gap: 4px;
}
.img-dot {
  width: 6px; height: 6px; border-radius: 50%;
  background: rgba(255,255,255,0.6); cursor: pointer; transition: .2s;
}
.img-dot.active { background: white; width: 14px; border-radius: 3px; }
.product-badge {
  position: absolute; top: 10px; left: 10px;
  background: var(--gold); color: white; font-size: 10px;
  font-weight: 700; padding: 3px 8px; border-radius: 4px; letter-spacing: .5px;
}
.out-badge { background: var(--red) !important; }
.product-body { padding: 14px; }
.product-cat { font-size: 11px; color: var(--gold-dark); font-weight: 600; text-transform: uppercase; letter-spacing: .8px; margin-bottom: 4px; }
.product-name { font-size: 15px; font-weight: 600; margin-bottom: 6px; line-height: 1.3; }
.product-price { font-family: 'Playfair Display', serif; font-size: 19px; font-weight: 700; color: var(--dark); }
.product-price span { font-size: 12px; font-family: 'DM Sans', sans-serif; color: var(--text-light); font-weight: 400; }
.product-stock { font-size: 12px; color: var(--text-light); margin-top: 4px; }
.product-stock.low { color: var(--red); }
.product-footer { display: flex; gap: 8px; padding: 0 14px 14px; }
.add-btn {
  flex: 1; background: var(--gold); color: white; border: none;
  border-radius: 8px; padding: 9px; font-size: 13px; font-weight: 600;
  cursor: pointer; font-family: 'DM Sans', sans-serif; transition: .2s;
}
.add-btn:hover { background: var(--gold-dark); }
.add-btn:disabled { background: #CCC; cursor: not-allowed; }
.view-btn {
  background: var(--cream); border: 1.5px solid #DDD4C2; color: var(--text);
  border-radius: 8px; padding: 9px 12px; font-size: 13px; cursor: pointer;
  font-family: 'DM Sans', sans-serif; transition: .2s;
}
.view-btn:hover { border-color: var(--gold); color: var(--gold-dark); }
/* ── MODAL BASE ── */
.modal-overlay {
  position: fixed; inset: 0; background: rgba(26,18,8,0.55);
  backdrop-filter: blur(4px); z-index: 200;
  display: flex; align-items: center; justify-content: center;
  padding: 20px; opacity: 0; pointer-events: none; transition: .25s;
}
.modal-overlay.open { opacity: 1; pointer-events: all; }
.modal {
  background: var(--white); border-radius: 18px;
  box-shadow: var(--shadow-lg); width: 100%; max-width: 640px;
  max-height: 90vh; overflow-y: auto;
  transform: translateY(16px); transition: .3s;
}
.modal-overlay.open .modal { transform: translateY(0); }
.modal-header {
  padding: 24px 24px 0;
  display: flex; align-items: flex-start; justify-content: space-between;
}
.modal-title { font-family: 'Playfair Display', serif; font-size: 22px; font-weight: 700; }
.modal-close {
  background: var(--cream); border: none; width: 32px; height: 32px;
  border-radius: 50%; cursor: pointer; font-size: 16px;
  display: flex; align-items: center; justify-content: center; color: var(--text);
  flex-shrink: 0; margin-left: 12px; transition: .2s;
}
.modal-close:hover { background: #EEE; }
.modal-body { padding: 20px 24px 24px; }
/* ── PRODUCT DETAIL MODAL ── */
.pd-gallery { position: relative; border-radius: 12px; overflow: hidden; height: 280px; background: #F5F0E8; margin-bottom: 20px; }
.pd-gallery img { width: 100%; height: 100%; object-fit: cover; }
.pd-gallery-nav {
  position: absolute; top: 50%; transform: translateY(-50%);
  display: flex; justify-content: space-between; width: 100%; padding: 0 12px;
}
.pd-gallery-nav button {
  background: rgba(255,255,255,0.9); border: none; width: 36px; height: 36px;
  border-radius: 50%; cursor: pointer; font-size: 16px; transition: .2s;
  display: flex; align-items: center; justify-content: center;
}
.pd-gallery-nav button:hover { background: white; }
.pd-thumbs { display: flex; gap: 8px; margin-bottom: 18px; flex-wrap: wrap; }
.pd-thumb {
  width: 60px; height: 60px; border-radius: 8px; object-fit: cover;
  border: 2px solid transparent; cursor: pointer; transition: .2s;
}
.pd-thumb.active { border-color: var(--gold); }
.pd-meta { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-bottom: 18px; }
.pd-meta-item { background: var(--cream); border-radius: 8px; padding: 10px 14px; }
.pd-meta-label { font-size: 11px; color: var(--text-light); font-weight: 600; text-transform: uppercase; letter-spacing: .6px; }
.pd-meta-val { font-size: 16px; font-weight: 700; color: var(--dark); margin-top: 2px; }
.qty-wrap { display: flex; align-items: center; gap: 12px; margin-bottom: 18px; }
.qty-ctrl {
  display: flex; align-items: center; gap: 0; border: 1.5px solid #DDD4C2; border-radius: 8px; overflow: hidden;
}
.qty-ctrl button {
  background: var(--cream); border: none; width: 36px; height: 36px;
  cursor: pointer; font-size: 18px; display: flex; align-items: center; justify-content: center;
  transition: .2s;
}
.qty-ctrl button:hover { background: #EEE; }
.qty-ctrl span {
  min-width: 40px; text-align: center; font-weight: 700; font-size: 16px;
  padding: 0 4px;
}
.qty-total { font-size: 20px; font-weight: 700; font-family: 'Playfair Display', serif; }
/* ── CART ── */
.cart-items { display: flex; flex-direction: column; gap: 14px; }
.cart-item {
  display: flex; gap: 14px; align-items: center;
  background: var(--cream); border-radius: 10px; padding: 12px;
}
.cart-item-img {
  width: 64px; height: 64px; border-radius: 8px; object-fit: cover; flex-shrink: 0;
}
.cart-item-info { flex: 1; }
.cart-item-name { font-weight: 600; font-size: 14px; margin-bottom: 2px; }
.cart-item-price { font-size: 13px; color: var(--text-light); }
.cart-item-right { display: flex; flex-direction: column; align-items: flex-end; gap: 6px; }
.cart-item-total { font-weight: 700; font-size: 16px; }
.cart-item-remove { background: none; border: none; color: var(--red); cursor: pointer; font-size: 18px; }
.cart-summary { border-top: 1.5px solid #EDE8DF; margin-top: 20px; padding-top: 16px; }
.cart-summary-row { display: flex; justify-content: space-between; font-size: 15px; margin-bottom: 8px; }
.cart-summary-row.total { font-weight: 700; font-size: 18px; border-top: 1.5px solid #EDE8DF; padding-top: 10px; margin-top: 4px; }
.checkout-btn {
  width: 100%; background: var(--gold); color: white; border: none;
  border-radius: 12px; padding: 15px; font-size: 16px; font-weight: 700;
  font-family: 'DM Sans', sans-serif; cursor: pointer; margin-top: 16px;
  transition: .2s;
}
.checkout-btn:hover { background: var(--gold-dark); }
/* ── CHECKOUT FORM ── */
.form-group { margin-bottom: 16px; }
.form-label { display: block; font-size: 13px; font-weight: 600; margin-bottom: 6px; color: var(--text); }
.form-input, .form-select, .form-textarea {
  width: 100%; border: 1.5px solid #DDD4C2; border-radius: 8px;
  padding: 10px 14px; font-size: 14px; font-family: 'DM Sans', sans-serif;
  outline: none; transition: .2s; background: white; color: var(--dark);
}
.form-input:focus, .form-select:focus, .form-textarea:focus { border-color: var(--gold); }
.form-textarea { resize: vertical; min-height: 70px; }
.form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
.payment-options { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-bottom: 16px; }
.pay-opt {
  border: 2px solid #DDD4C2; border-radius: 10px; padding: 12px 8px;
  text-align: center; cursor: pointer; transition: .2s; background: white;
}
.pay-opt.selected { border-color: var(--gold); background: #FFF8E8; }
.pay-opt .pay-icon { font-size: 22px; margin-bottom: 4px; }
.pay-opt .pay-label { font-size: 12px; font-weight: 600; }
.upi-box {
  background: var(--cream); border-radius: 10px; padding: 14px; margin-bottom: 16px;
  border: 1.5px solid #DDD4C2; text-align: center;
}
.upi-id { font-size: 18px; font-weight: 700; color: var(--gold-dark); letter-spacing: 1px; margin-top: 4px; }
.upi-note { font-size: 12px; color: var(--text-light); margin-top: 4px; }
.online-note { background: #E8F5EE; border-radius: 10px; padding: 14px; margin-bottom: 16px; }
.online-note p { font-size: 13px; color: var(--green); }
/* ── ADMIN PANEL ── */
.admin-panel { max-width: 900px; }
.admin-tabs { display: flex; gap: 4px; margin-bottom: 24px; background: var(--cream); border-radius: 10px; padding: 4px; }
.admin-tab {
  flex: 1; background: none; border: none; border-radius: 8px; padding: 9px 14px;
  font-size: 14px; font-family: 'DM Sans', sans-serif; cursor: pointer;
  color: var(--text-light); font-weight: 500; transition: .2s;
}
.admin-tab.active { background: white; color: var(--dark); font-weight: 600; box-shadow: var(--shadow); }
.admin-section { display: none; }
.admin-section.active { display: block; }
.settings-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
.settings-card { background: var(--cream); border-radius: 12px; padding: 18px; }
.settings-card h4 { font-size: 15px; font-weight: 700; margin-bottom: 14px; }
/* Item manager */
.item-manager-grid { display: flex; flex-direction: column; gap: 10px; }
.admin-item-row {
  display: flex; align-items: center; gap: 12px;
  background: var(--cream); border-radius: 10px; padding: 12px 14px;
}
.admin-item-img { width: 48px; height: 48px; border-radius: 8px; object-fit: cover; }
.admin-item-info { flex: 1; }
.admin-item-name { font-weight: 600; font-size: 14px; }
.admin-item-cat { font-size: 12px; color: var(--text-light); }
.admin-item-price {
  border: 1.5px solid #DDD4C2; border-radius: 6px; padding: 5px 8px;
  width: 90px; font-size: 14px; font-family: 'DM Sans', sans-serif; text-align: right;
}
.admin-item-qty {
  border: 1.5px solid #DDD4C2; border-radius: 6px; padding: 5px 8px;
  width: 70px; font-size: 14px; font-family: 'DM Sans', sans-serif; text-align: center;
}
.save-item-btn {
  background: var(--green); color: white; border: none; border-radius: 6px;
  padding: 7px 14px; font-size: 12px; font-weight: 600; cursor: pointer;
  font-family: 'DM Sans', sans-serif; transition: .2s;
}
.save-item-btn:hover { background: var(--green-light); }
/* Orders list */
.order-card {
  border: 1.5px solid #DDD4C2; border-radius: 12px; padding: 16px; margin-bottom: 12px;
}
.order-card-header { display: flex; justify-content: space-between; margin-bottom: 10px; }
.order-id { font-weight: 700; font-size: 14px; color: var(--gold-dark); }
.order-status {
  font-size: 12px; font-weight: 700; padding: 3px 10px; border-radius: 20px;
  background: #FFF0D0; color: var(--gold-dark);
}
.order-status.confirmed { background: #E0F2EB; color: var(--green); }
.order-customer { font-size: 14px; font-weight: 600; }
.order-date { font-size: 12px; color: var(--text-light); }
.order-items-list { font-size: 13px; color: var(--text-light); margin: 8px 0; }
.order-total { font-weight: 700; font-size: 16px; }
.confirm-order-btn {
  background: var(--green); color: white; border: none; border-radius: 6px;
  padding: 6px 14px; font-size: 12px; font-weight: 600; cursor: pointer;
  font-family: 'DM Sans', sans-serif;
}
/* ── SUCCESS ── */
.success-screen { text-align: center; padding: 32px 16px; }
.success-icon {
  width: 72px; height: 72px; border-radius: 50%;
  background: linear-gradient(135deg, var(--green), var(--green-light));
  display: flex; align-items: center; justify-content: center;
  font-size: 32px; margin: 0 auto 18px;
}
.success-title { font-family: 'Playfair Display', serif; font-size: 26px; font-weight: 700; margin-bottom: 8px; }
.success-sub { color: var(--text-light); font-size: 14px; line-height: 1.6; margin-bottom: 20px; }
.success-order-id { font-size: 13px; background: var(--cream); border-radius: 8px; padding: 10px 16px; display: inline-block; }
.continue-btn {
  background: var(--gold); color: white; border: none; border-radius: 12px;
  padding: 13px 32px; font-size: 15px; font-weight: 700;
  font-family: 'DM Sans', sans-serif; cursor: pointer; margin-top: 20px; transition: .2s;
}
.continue-btn:hover { background: var(--gold-dark); }
/* ── TOAST ── */
.toast {
  position: fixed; bottom: 24px; right: 24px; z-index: 999;
  background: var(--dark); color: white; padding: 12px 20px;
  border-radius: 10px; font-size: 14px; font-weight: 500;
  box-shadow: var(--shadow-lg); transform: translateY(80px); opacity: 0;
  transition: .35s cubic-bezier(.34,1.56,.64,1);
  display: flex; align-items: center; gap: 10px;
}
.toast.show { transform: translateY(0); opacity: 1; }
.toast.success { border-left: 4px solid var(--green); }
.toast.error { border-left: 4px solid var(--red); }
/* ── EMPTY ── */
.empty-state { text-align: center; padding: 64px 20px; }
.empty-icon { font-size: 56px; margin-bottom: 16px; }
.empty-title { font-family: 'Playfair Display', serif; font-size: 22px; font-weight: 700; margin-bottom: 6px; }
.empty-sub { color: var(--text-light); font-size: 14px; }
/* ── FOOTER ── */
footer {
  background: var(--dark); color: rgba(255,255,255,0.55);
  text-align: center; padding: 28px 20px; margin-top: 64px;
  font-size: 13px;
}
footer strong { color: var(--gold-light); }
/* ── RESPONSIVE ── */
@media (max-width: 640px) {
  nav { padding: 0 14px; }
  .nav-title { font-size: 16px; }
  main { padding: 20px 14px; }
  .product-grid { grid-template-columns: repeat(auto-fill, minmax(160px, 1fr)); gap: 14px; }
  .form-row { grid-template-columns: 1fr; }
  .settings-grid { grid-template-columns: 1fr; }
  .payment-options { grid-template-columns: 1fr 1fr 1fr; }
  .admin-tabs { gap: 2px; }
  .admin-tab { font-size: 12px; padding: 8px 8px; }
}
@media (max-width: 380px) {
  .product-grid { grid-template-columns: repeat(2, 1fr); }
}
/* ── ADMIN LOGIN ── */
.admin-login { text-align: center; padding: 32px 0; }
.admin-login h3 { font-family: 'Playfair Display', serif; font-size: 22px; margin-bottom: 18px; }
.login-btn {
  background: var(--gold); color: white; border: none; border-radius: 10px;
  padding: 12px 32px; font-size: 15px; font-weight: 700;
  font-family: 'DM Sans', sans-serif; cursor: pointer; margin-top: 8px; transition: .2s; width: 100%;
}
.login-btn:hover { background: var(--gold-dark); }
/* Category pills in product detail */
.pd-cat-pill {
  display: inline-block; background: #FFF4DC; color: var(--gold-dark);
  border-radius: 20px; padding: 3px 12px; font-size: 12px; font-weight: 700;
  text-transform: uppercase; letter-spacing: .5px; margin-bottom: 10px;
}
.add-to-cart-main {
  width: 100%; background: var(--gold); color: white; border: none;
  border-radius: 12px; padding: 14px; font-size: 15px; font-weight: 700;
  font-family: 'DM Sans', sans-serif; cursor: pointer; transition: .2s;
}
.add-to-cart-main:hover { background: var(--gold-dark); }
.add-to-cart-main:disabled { background: #CCC; cursor: not-allowed; }
</style>
</head>
<body>

<div id="topbar">✦ Free Delivery on Orders Above ₹500 &nbsp;|&nbsp; COD & UPI Available ✦</div>

<nav>
  <div class="nav-brand">
    <div class="nav-logo">GT</div>
    <div class="nav-title">Goyal <span>Traders</span></div>
  </div>
  <div class="nav-right">
    <button class="admin-btn" onclick="openAdmin()">⚙ Admin</button>
    <button class="cart-btn" onclick="openCart()">
      🛒 Cart <span class="cart-badge" id="cartCount">0</span>
    </button>
  </div>
</nav>

<div class="hero">
  <div class="hero-eyebrow">Trusted Since 1995</div>
  <h1>Quality Products,<br/><span>Delivered Fast</span></h1>
  <p>Browse our curated selection of premium goods. Book online, pay your way.</p>
  <div class="hero-search">
    <input type="text" id="searchInput" placeholder="Search products..." oninput="filterProducts()"/>
    <button onclick="filterProducts()">Search</button>
  </div>
</div>

<div class="filters-bar" id="filtersBar"></div>

<main>
  <div class="section-header">
    <div class="section-title">Our Products</div>
    <div class="items-count" id="itemsCount"></div>
  </div>
  <div class="product-grid" id="productGrid"></div>
  <div id="emptyState" style="display:none">
    <div class="empty-state">
      <div class="empty-icon">🔍</div>
      <div class="empty-title">No products found</div>
      <div class="empty-sub">Try a different search or category</div>
    </div>
  </div>
</main>

<footer>
  <strong>Goyal Traders</strong> — Your trusted online booking store.<br/>
  All bookings are confirmed via email. &copy; 2024 Goyal Traders.
</footer>

<!-- ── PRODUCT DETAIL MODAL ── -->
<div class="modal-overlay" id="productModal">
  <div class="modal" style="max-width:600px">
    <div class="modal-header">
      <div class="modal-title" id="pdTitle"></div>
      <button class="modal-close" onclick="closeModal('productModal')">✕</button>
    </div>
    <div class="modal-body">
      <div class="pd-gallery">
        <img id="pdMainImg" src="" alt=""/>
        <div class="pd-gallery-nav">
          <button onclick="pdNav(-1)">‹</button>
          <button onclick="pdNav(1)">›</button>
        </div>
      </div>
      <div class="pd-thumbs" id="pdThumbs"></div>
      <div id="pdCat" class="pd-cat-pill"></div>
      <div class="pd-meta" id="pdMeta"></div>
      <div class="qty-wrap">
        <div class="qty-ctrl">
          <button onclick="changePdQty(-1)">−</button>
          <span id="pdQtyVal">1</span>
          <button onclick="changePdQty(1)">+</button>
        </div>
        <div>
          <div style="font-size:12px;color:var(--text-light);margin-bottom:2px">Total</div>
          <div class="qty-total" id="pdQtyTotal">₹0</div>
        </div>
      </div>
      <button class="add-to-cart-main" id="pdAddBtn" onclick="addFromDetail()">Add to Cart</button>
    </div>
  </div>
</div>

<!-- ── CART MODAL ── -->
<div class="modal-overlay" id="cartModal">
  <div class="modal" style="max-width:560px">
    <div class="modal-header">
      <div class="modal-title">🛒 Your Cart</div>
      <button class="modal-close" onclick="closeModal('cartModal')">✕</button>
    </div>
    <div class="modal-body">
      <div id="cartContent"></div>
    </div>
  </div>
</div>

<!-- ── CHECKOUT MODAL ── -->
<div class="modal-overlay" id="checkoutModal">
  <div class="modal" style="max-width:580px">
    <div class="modal-header">
      <div class="modal-title">📦 Complete Your Booking</div>
      <button class="modal-close" onclick="closeModal('checkoutModal')">✕</button>
    </div>
    <div class="modal-body" id="checkoutBody"></div>
  </div>
</div>

<!-- ── SUCCESS MODAL ── -->
<div class="modal-overlay" id="successModal">
  <div class="modal" style="max-width:480px">
    <div class="modal-body">
      <div class="success-screen">
        <div class="success-icon">✓</div>
        <div class="success-title">Booking Confirmed!</div>
        <div class="success-sub">
          Your order has been placed successfully.<br/>
          A confirmation email has been sent to you and the store owner.
        </div>
        <div class="success-order-id" id="successOrderId"></div>
        <button class="continue-btn" onclick="continueShopping()">Continue Shopping</button>
      </div>
    </div>
  </div>
</div>

<!-- ── ADMIN MODAL ── -->
<div class="modal-overlay" id="adminModal">
  <div class="modal admin-panel" style="max-width:860px">
    <div class="modal-header">
      <div class="modal-title">⚙ Admin Panel — Goyal Traders</div>
      <button class="modal-close" onclick="closeModal('adminModal')">✕</button>
    </div>
    <div class="modal-body" id="adminBody"></div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
// ═══════════════════════════════════════════
//  DATA & STATE
// ═══════════════════════════════════════════
const PLACEHOLDER_IMGS = [
  'https://images.unsplash.com/photo-1542838132-92c53300491e?w=400&q=80',
  'https://images.unsplash.com/photo-1506617564039-2f3b650b7010?w=400&q=80',
  'https://images.unsplash.com/photo-1584362917165-526a968579e8?w=400&q=80',
  'https://images.unsplash.com/photo-1585586941406-b8da4bfb6d38?w=400&q=80',
  'https://images.unsplash.com/photo-1556740714-a8395b3bf30f?w=400&q=80',
  'https://images.unsplash.com/photo-1550583724-b2692b85b150?w=400&q=80',
  'https://images.unsplash.com/photo-1610832958506-aa56368176cf?w=400&q=80',
  'https://images.unsplash.com/photo-1598632640487-6ea4a4e8b963?w=400&q=80',
  'https://images.unsplash.com/photo-1553062407-98eeb64c6a62?w=400&q=80',
  'https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=400&q=80',
];

const CATEGORIES = ['All','Groceries','Spices','Pulses','Oils','Beverages','Snacks','Household','Dairy','Personal Care'];

// Generate 30 sample products (owner can add more via admin)
function makeProducts() {
  const items = [
    // Groceries
    {name:'Premium Basmati Rice',cat:'Groceries',price:120,qty:500,unit:'kg',desc:'Long grain aromatic basmati rice, ideal for biryani and pulao.'},
    {name:'Whole Wheat Atta',cat:'Groceries',price:55,qty:800,unit:'kg',desc:'Stone-ground whole wheat flour, rich in fiber.'},
    {name:'Sugar (Fine)',cat:'Groceries',price:45,qty:1000,unit:'kg',desc:'Pure refined white sugar.'},
    {name:'Salt (Iodized)',cat:'Groceries',price:20,qty:900,unit:'kg',desc:'Double-fortified iodized salt.'},
    // Spices
    {name:'Turmeric Powder',cat:'Spices',price:85,qty:300,unit:'500g',desc:'Pure haldi powder from Erode farms.'},
    {name:'Red Chilli Powder',cat:'Spices',price:110,qty:250,unit:'500g',desc:'Bright red Kashmiri chilli powder.'},
    {name:'Garam Masala',cat:'Spices',price:95,qty:200,unit:'200g',desc:'Authentic blend of 12 premium spices.'},
    {name:'Cumin Seeds',cat:'Spices',price:75,qty:350,unit:'250g',desc:'Rajasthani jeera, whole roasted.'},
    {name:'Coriander Powder',cat:'Spices',price:70,qty:280,unit:'250g',desc:'Fresh ground dhania powder.'},
    // Pulses
    {name:'Toor Dal',cat:'Pulses',price:135,qty:600,unit:'kg',desc:'Premium arhar/toor dal.'},
    {name:'Chana Dal',cat:'Pulses',price:115,qty:550,unit:'kg',desc:'Split chickpea lentil.'},
    {name:'Moong Dal',cat:'Pulses',price:130,qty:450,unit:'kg',desc:'Yellow split moong.'},
    {name:'Rajma (Red Kidney)',cat:'Pulses',price:145,qty:400,unit:'kg',desc:'Dark red kidney beans.'},
    // Oils
    {name:'Mustard Oil',cat:'Oils',price:180,qty:300,unit:'litre',desc:'Cold-pressed kachi ghani mustard oil.'},
    {name:'Refined Sunflower Oil',cat:'Oils',price:155,qty:400,unit:'litre',desc:'Lite & healthy refined oil.'},
    {name:'Pure Desi Ghee',cat:'Oils',price:650,qty:200,unit:'500g',desc:'100% pure cow ghee.'},
    // Beverages
    {name:'Tea (CTC)',cat:'Beverages',price:280,qty:350,unit:'500g',desc:'Strong Assam CTC black tea.'},
    {name:'Instant Coffee',cat:'Beverages',price:420,qty:200,unit:'200g',desc:'Premium freeze-dried coffee.'},
    {name:'Mango Squash',cat:'Beverages',price:140,qty:300,unit:'750ml',desc:'Natural mango concentrate.'},
    // Snacks
    {name:'Namkeen Mix',cat:'Snacks',price:60,qty:500,unit:'500g',desc:'Crispy savory mix blend.'},
    {name:'Papad (Urad)',cat:'Snacks',price:75,qty:400,unit:'200g',desc:'Thin urad dal papad.'},
    {name:'Biscuits Assorted',cat:'Snacks',price:45,qty:600,unit:'pack',desc:'Mixed assorted biscuits pack.'},
    // Household
    {name:'Washing Powder',cat:'Household',price:220,qty:400,unit:'kg',desc:'Heavy-duty laundry detergent.'},
    {name:'Dish Wash Bar',cat:'Household',price:35,qty:700,unit:'piece',desc:'Grease-cutting dish bar.'},
    {name:'Phenyl (Floor Cleaner)',cat:'Household',price:90,qty:350,unit:'litre',desc:'Pine fragrance floor cleaner.'},
    // Dairy
    {name:'Full Cream Milk Powder',cat:'Dairy',price:340,qty:250,unit:'500g',desc:'Fortified whole milk powder.'},
    {name:'Condensed Milk',cat:'Dairy',price:90,qty:300,unit:'400g',desc:'Sweetened condensed milk.'},
    // Personal Care
    {name:'Neem Soap',cat:'Personal Care',price:40,qty:800,unit:'piece',desc:'Antibacterial neem herbal soap.'},
    {name:'Coconut Hair Oil',cat:'Personal Care',price:120,qty:450,unit:'200ml',desc:'Pure cold-pressed coconut oil.'},
    {name:'Toothpaste Herbal',cat:'Personal Care',price:85,qty:500,unit:'150g',desc:'Ayurvedic herbal toothpaste.'},
  ];
  return items.map((item, i) => ({
    id: i+1,
    ...item,
    images: [
      PLACEHOLDER_IMGS[i % PLACEHOLDER_IMGS.length],
      PLACEHOLDER_IMGS[(i+1) % PLACEHOLDER_IMGS.length],
      PLACEHOLDER_IMGS[(i+2) % PLACEHOLDER_IMGS.length],
    ],
  }));
}

let products = JSON.parse(localStorage.getItem('gt_products') || 'null') || makeProducts();
let cart = JSON.parse(localStorage.getItem('gt_cart') || '[]');
let orders = JSON.parse(localStorage.getItem('gt_orders') || '[]');
let settings = JSON.parse(localStorage.getItem('gt_settings') || 'null') || {
  ownerEmail: 'goyaltraders@gmail.com',
  ownerName: 'Goyal Traders',
  ownerPhone: '9876543210',
  upiId: 'goyaltraders@upi',
  storeName: 'Goyal Traders',
  deliveryCharge: 40,
  freeDeliveryAbove: 500,
};

let activeCategory = 'All';
let currentProduct = null;
let pdQty = 1;
let pdImgIdx = 0;
let checkoutPayMethod = 'cod';
let adminLoggedIn = false;
let adminActiveTab = 'items';

// ═══════════════════════════════════════════
//  SAVE
// ═══════════════════════════════════════════
function save() {
  localStorage.setItem('gt_products', JSON.stringify(products));
  localStorage.setItem('gt_cart', JSON.stringify(cart));
  localStorage.setItem('gt_orders', JSON.stringify(orders));
  localStorage.setItem('gt_settings', JSON.stringify(settings));
}

// ═══════════════════════════════════════════
//  RENDER FILTERS
// ═══════════════════════════════════════════
function renderFilters() {
  const bar = document.getElementById('filtersBar');
  bar.innerHTML = CATEGORIES.map(c =>
    `<button class="filter-chip${c===activeCategory?' active':''}" onclick="setCategory('${c}')">${c}</button>`
  ).join('');
}

function setCategory(cat) {
  activeCategory = cat;
  renderFilters();
  renderProducts();
}

// ═══════════════════════════════════════════
//  RENDER PRODUCTS
// ═══════════════════════════════════════════
function renderProducts() {
  const q = document.getElementById('searchInput').value.toLowerCase().trim();
  let list = products.filter(p => {
    const matchCat = activeCategory==='All' || p.cat===activeCategory;
    const matchQ = !q || p.name.toLowerCase().includes(q) || p.cat.toLowerCase().includes(q);
    return matchCat && matchQ;
  });
  document.getElementById('itemsCount').textContent = `${list.length} item${list.length!==1?'s':''}`;
  const grid = document.getElementById('productGrid');
  const empty = document.getElementById('emptyState');
  if (!list.length) { grid.innerHTML=''; empty.style.display=''; return; }
  empty.style.display = 'none';
  grid.innerHTML = list.map(p => {
    const img = p.images[0];
    const inCart = cart.find(c=>c.id===p.id);
    const outOfStock = p.qty === 0;
    return `
    <div class="product-card" onclick="openProduct(${p.id})">
      <div class="product-img-wrap">
        <img src="${img}" alt="${p.name}" loading="lazy"/>
        ${outOfStock?'<span class="product-badge out-badge">Out of Stock</span>':p.qty<10?'<span class="product-badge" style="background:var(--red)">Low Stock</span>':''}
        ${p.images.length>1?`<div class="product-img-dots">${p.images.map((_,i)=>`<div class="img-dot${i===0?' active':''}"></div>`).join('')}</div>`:''}
      </div>
      <div class="product-body">
        <div class="product-cat">${p.cat}</div>
        <div class="product-name">${p.name}</div>
        <div class="product-price">₹${p.price} <span>/ ${p.unit}</span></div>
        <div class="product-stock${p.qty<10?' low':''}">${outOfStock?'Unavailable':`${p.qty} ${p.unit} available`}</div>
      </div>
      <div class="product-footer" onclick="event.stopPropagation()">
        <button class="add-btn" ${outOfStock?'disabled':''} onclick="quickAdd(${p.id})">${inCart?'✓ Added':'Add to Cart'}</button>
        <button class="view-btn" onclick="openProduct(${p.id})">View</button>
      </div>
    </div>`;
  }).join('');
}

function filterProducts() { renderProducts(); }

// ═══════════════════════════════════════════
//  PRODUCT DETAIL
// ═══════════════════════════════════════════
function openProduct(id) {
  currentProduct = products.find(p=>p.id===id);
  pdQty = 1;
  pdImgIdx = 0;
  if (!currentProduct) return;
  const p = currentProduct;
  document.getElementById('pdTitle').textContent = p.name;
  document.getElementById('pdCat').textContent = p.cat;
  document.getElementById('pdMainImg').src = p.images[0];
  document.getElementById('pdThumbs').innerHTML = p.images.map((img,i)=>
    `<img class="pd-thumb${i===0?' active':''}" src="${img}" onclick="pdSetImg(${i})" alt=""/>`
  ).join('');
  document.getElementById('pdMeta').innerHTML = `
    <div class="pd-meta-item"><div class="pd-meta-label">Price</div><div class="pd-meta-val">₹${p.price} / ${p.unit}</div></div>
    <div class="pd-meta-item"><div class="pd-meta-label">Available Stock</div><div class="pd-meta-val">${p.qty} ${p.unit}</div></div>
  `;
  updatePdTotal();
  const addBtn = document.getElementById('pdAddBtn');
  addBtn.disabled = p.qty===0;
  addBtn.textContent = p.qty===0?'Out of Stock':'Add to Cart';
  openModal('productModal');
}

function pdSetImg(i) {
  pdImgIdx = i;
  document.getElementById('pdMainImg').src = currentProduct.images[i];
  document.querySelectorAll('.pd-thumb').forEach((t,idx)=>t.classList.toggle('active',idx===i));
}

function pdNav(d) {
  const imgs = currentProduct.images;
  pdImgIdx = (pdImgIdx+d+imgs.length)%imgs.length;
  pdSetImg(pdImgIdx);
}

function changePdQty(d) {
  const max = currentProduct.qty;
  pdQty = Math.max(1, Math.min(max, pdQty+d));
  document.getElementById('pdQtyVal').textContent = pdQty;
  updatePdTotal();
}

function updatePdTotal() {
  document.getElementById('pdQtyTotal').textContent = `₹${(currentProduct.price*pdQty).toLocaleString('en-IN')}`;
}

function addFromDetail() {
  addToCart(currentProduct.id, pdQty);
  closeModal('productModal');
}

// ═══════════════════════════════════════════
//  CART
// ═══════════════════════════════════════════
function quickAdd(id) {
  addToCart(id, 1);
}

function addToCart(id, qty) {
  const product = products.find(p=>p.id===id);
  if (!product || product.qty===0) return;
  const existing = cart.find(c=>c.id===id);
  if (existing) {
    existing.qty = Math.min(existing.qty+qty, product.qty);
  } else {
    cart.push({id, qty, price: product.price});
  }
  save();
  updateCartBadge();
  renderProducts();
  showToast(`✓ ${product.name} added to cart`, 'success');
}

function updateCartBadge() {
  const total = cart.reduce((s,c)=>s+c.qty,0);
  document.getElementById('cartCount').textContent = total;
}

function removeFromCart(id) {
  cart = cart.filter(c=>c.id!==id);
  save();
  updateCartBadge();
  renderProducts();
  renderCart();
}

function updateCartQty(id, delta) {
  const item = cart.find(c=>c.id===id);
  const product = products.find(p=>p.id===id);
  if (!item || !product) return;
  item.qty = Math.max(1, Math.min(item.qty+delta, product.qty));
  save();
  updateCartBadge();
  renderCart();
}

function openCart() {
  renderCart();
  openModal('cartModal');
}

function renderCart() {
  const el = document.getElementById('cartContent');
  if (!cart.length) {
    el.innerHTML = `<div class="empty-state" style="padding:40px 0">
      <div class="empty-icon">🛒</div>
      <div class="empty-title">Your cart is empty</div>
      <div class="empty-sub">Add some products to get started</div>
    </div>`;
    return;
  }
  const subtotal = cart.reduce((s,c)=>s+c.qty*c.price,0);
  const delivery = subtotal >= settings.freeDeliveryAbove ? 0 : settings.deliveryCharge;
  const total = subtotal + delivery;
  el.innerHTML = `
    <div class="cart-items">
      ${cart.map(item=>{
        const p = products.find(pr=>pr.id===item.id);
        if (!p) return '';
        return `<div class="cart-item">
          <img class="cart-item-img" src="${p.images[0]}" alt="${p.name}"/>
          <div class="cart-item-info">
            <div class="cart-item-name">${p.name}</div>
            <div class="cart-item-price">₹${p.price} / ${p.unit}</div>
          </div>
          <div class="cart-item-right">
            <div class="cart-item-total">₹${(item.qty*item.price).toLocaleString('en-IN')}</div>
            <div style="display:flex;align-items:center;gap:6px">
              <div class="qty-ctrl" style="transform:scale(.88)">
                <button onclick="updateCartQty(${item.id},-1)">−</button>
                <span>${item.qty}</span>
                <button onclick="updateCartQty(${item.id},1)">+</button>
              </div>
              <button class="cart-item-remove" onclick="removeFromCart(${item.id})">🗑</button>
            </div>
          </div>
        </div>`;
      }).join('')}
    </div>
    <div class="cart-summary">
      <div class="cart-summary-row"><span>Subtotal</span><span>₹${subtotal.toLocaleString('en-IN')}</span></div>
      <div class="cart-summary-row"><span>Delivery</span><span>${delivery===0?'<span style="color:var(--green)">FREE</span>':'₹'+delivery}</span></div>
      <div class="cart-summary-row total"><span>Total</span><span>₹${total.toLocaleString('en-IN')}</span></div>
    </div>
    <button class="checkout-btn" onclick="openCheckout()">Proceed to Checkout →</button>
  `;
}

// ═══════════════════════════════════════════
//  CHECKOUT
// ═══════════════════════════════════════════
function openCheckout() {
  closeModal('cartModal');
  checkoutPayMethod = 'cod';
  renderCheckout();
  openModal('checkoutModal');
}

function renderCheckout() {
  const subtotal = cart.reduce((s,c)=>s+c.qty*c.price,0);
  const delivery = subtotal >= settings.freeDeliveryAbove ? 0 : settings.deliveryCharge;
  const total = subtotal + delivery;
  const el = document.getElementById('checkoutBody');
  el.innerHTML = `
    <div class="form-group">
      <div class="form-label">Full Name *</div>
      <input class="form-input" id="co_name" placeholder="Your full name"/>
    </div>
    <div class="form-row">
      <div class="form-group">
        <div class="form-label">Phone *</div>
        <input class="form-input" id="co_phone" placeholder="10-digit mobile" type="tel" maxlength="10"/>
      </div>
      <div class="form-group">
        <div class="form-label">Email *</div>
        <input class="form-input" id="co_email" placeholder="your@email.com" type="email"/>
      </div>
    </div>
    <div class="form-group">
      <div class="form-label">Delivery Address *</div>
      <textarea class="form-textarea" id="co_address" placeholder="House No, Street, Area, City, Pincode"></textarea>
    </div>
    <div class="form-group">
      <div class="form-label">Special Instructions (optional)</div>
      <textarea class="form-textarea" id="co_notes" placeholder="Any notes for the order..." style="min-height:50px"></textarea>
    </div>
    <div style="margin-bottom:12px;font-weight:600;font-size:14px">Select Payment Method</div>
    <div class="payment-options">
      <div class="pay-opt${checkoutPayMethod==='cod'?' selected':''}" onclick="selectPay('cod')">
        <div class="pay-icon">💵</div>
        <div class="pay-label">Cash on Delivery</div>
      </div>
      <div class="pay-opt${checkoutPayMethod==='upi'?' selected':''}" onclick="selectPay('upi')">
        <div class="pay-icon">📱</div>
        <div class="pay-label">UPI Payment</div>
      </div>
      <div class="pay-opt${checkoutPayMethod==='online'?' selected':''}" onclick="selectPay('online')">
        <div class="pay-icon">💳</div>
        <div class="pay-label">Pay Online</div>
      </div>
    </div>
    <div id="payDetails"></div>
    <div style="background:var(--cream);border-radius:10px;padding:14px;margin-bottom:16px">
      <div style="font-weight:700;margin-bottom:8px;font-size:14px">Order Summary</div>
      ${cart.map(item=>{
        const p=products.find(pr=>pr.id===item.id);
        if(!p)return'';
        return `<div style="display:flex;justify-content:space-between;font-size:13px;margin-bottom:4px">
          <span>${p.name} × ${item.qty}</span><span>₹${(item.qty*item.price).toLocaleString('en-IN')}</span></div>`;
      }).join('')}
      <div style="border-top:1px solid #DDD4C2;margin-top:8px;padding-top:8px;display:flex;justify-content:space-between;font-weight:700">
        <span>Total (incl. delivery)</span><span>₹${total.toLocaleString('en-IN')}</span>
      </div>
    </div>
    <button class="checkout-btn" onclick="placeOrder()">✓ Confirm Booking</button>
  `;
  renderPayDetails();
}

function selectPay(method) {
  checkoutPayMethod = method;
  document.querySelectorAll('.pay-opt').forEach(el=>el.classList.remove('selected'));
  event.currentTarget.classList.add('selected');
  renderPayDetails();
}

function renderPayDetails() {
  const el = document.getElementById('payDetails');
  if (!el) return;
  if (checkoutPayMethod==='upi') {
    el.innerHTML = `<div class="upi-box">
      <div style="font-size:13px;color:var(--text-light)">Pay to UPI ID</div>
      <div class="upi-id">${settings.upiId}</div>
      <div class="upi-note">Send payment and enter UTR/transaction ID below</div>
      <input class="form-input" id="co_utr" placeholder="Enter UTR / Transaction ID" style="margin-top:10px"/>
    </div>`;
  } else if (checkoutPayMethod==='online') {
    el.innerHTML = `<div class="online-note">
      <p>💳 <strong>Online Payment:</strong> After booking confirmation, you'll receive a payment link on your email. Complete payment within 24 hours to confirm your order.</p>
    </div>`;
  } else {
    el.innerHTML = '';
  }
}

function placeOrder() {
  const name = document.getElementById('co_name').value.trim();
  const phone = document.getElementById('co_phone').value.trim();
  const email = document.getElementById('co_email').value.trim();
  const address = document.getElementById('co_address').value.trim();
  if (!name || !phone || !email || !address) {
    showToast('⚠ Please fill all required fields', 'error'); return;
  }
  if (!/^\d{10}$/.test(phone)) { showToast('⚠ Enter valid 10-digit phone', 'error'); return; }
  if (!/\S+@\S+\.\S+/.test(email)) { showToast('⚠ Enter valid email address', 'error'); return; }
  if (checkoutPayMethod==='upi') {
    const utr = document.getElementById('co_utr');
    if (!utr || !utr.value.trim()) { showToast('⚠ Enter UPI transaction ID', 'error'); return; }
  }
  const subtotal = cart.reduce((s,c)=>s+c.qty*c.price,0);
  const delivery = subtotal >= settings.freeDeliveryAbove ? 0 : settings.deliveryCharge;
  const total = subtotal + delivery;
  const orderId = 'GT-'+Date.now().toString().slice(-8);
  const notes = document.getElementById('co_notes').value.trim();
  const utr = checkoutPayMethod==='upi'&&document.getElementById('co_utr') ? document.getElementById('co_utr').value.trim() : '';
  const order = {
    id: orderId,
    date: new Date().toISOString(),
    customer: { name, phone, email, address, notes },
    items: cart.map(c=>{
      const p=products.find(pr=>pr.id===c.id);
      return { id:c.id, name:p?p.name:'', qty:c.qty, price:c.price, unit:p?p.unit:'' };
    }),
    subtotal, delivery, total,
    payment: { method: checkoutPayMethod, utr },
    status: 'Pending'
  };
  orders.unshift(order);
  // Deduct stock
  cart.forEach(c=>{ const p=products.find(pr=>pr.id===c.id); if(p) p.qty=Math.max(0,p.qty-c.qty); });
  cart = [];
  save();
  updateCartBadge();
  renderProducts();
  closeModal('checkoutModal');
  document.getElementById('successOrderId').innerHTML = `Order ID: <strong>${orderId}</strong><br/>Total: <strong>₹${total.toLocaleString('en-IN')}</strong> via <strong>${checkoutPayMethod.toUpperCase()}</strong>`;
  openModal('successModal');
  sendEmailNotification(order);
}

function sendEmailNotification(order) {
  // Simulate email notification
  const subject = encodeURIComponent(`New Order ${order.id} — ${settings.storeName}`);
  const body = encodeURIComponent(
    `New Booking Received!\n\nOrder ID: ${order.id}\nDate: ${new Date(order.date).toLocaleString()}\n\nCustomer Details:\nName: ${order.customer.name}\nPhone: ${order.customer.phone}\nEmail: ${order.customer.email}\nAddress: ${order.customer.address}\n\nItems:\n${order.items.map(i=>`- ${i.name} x${i.qty} (${i.unit}) = ₹${i.qty*i.price}`).join('\n')}\n\nSubtotal: ₹${order.subtotal}\nDelivery: ₹${order.delivery}\nTotal: ₹${order.total}\n\nPayment: ${order.payment.method.toUpperCase()}${order.payment.utr?'\nUTR: '+order.payment.utr:''}\n\nStatus: ${order.status}`
  );
  console.log('Email would be sent to:', settings.ownerEmail, 'and customer:', order.customer.email);
  // Open mailto for owner notification
  window.open(`mailto:${settings.ownerEmail}?subject=${subject}&body=${body}`, '_blank');
}

function continueShopping() {
  closeModal('successModal');
}

// ═══════════════════════════════════════════
//  ADMIN
// ═══════════════════════════════════════════
function openAdmin() {
  adminLoggedIn = false;
  renderAdminBody();
  openModal('adminModal');
}

function renderAdminBody() {
  const el = document.getElementById('adminBody');
  if (!adminLoggedIn) {
    el.innerHTML = `
      <div class="admin-login">
        <h3>🔐 Admin Login</h3>
        <div class="form-group">
          <div class="form-label">Password</div>
          <input class="form-input" id="adminPass" type="password" placeholder="Enter admin password" onkeydown="if(event.key==='Enter')doAdminLogin()"/>
        </div>
        <button class="login-btn" onclick="doAdminLogin()">Login to Admin Panel</button>
        <p style="font-size:12px;color:var(--text-light);margin-top:10px">Default password: <strong>goyal1234</strong></p>
      </div>`;
    return;
  }
  el.innerHTML = `
    <div class="admin-tabs">
      <button class="admin-tab${adminActiveTab==='items'?' active':''}" onclick="switchAdminTab('items')">📦 Products</button>
      <button class="admin-tab${adminActiveTab==='orders'?' active':''}" onclick="switchAdminTab('orders')">📋 Orders (${orders.length})</button>
      <button class="admin-tab${adminActiveTab==='settings'?' active':''}" onclick="switchAdminTab('settings')">⚙ Settings</button>
      <button class="admin-tab${adminActiveTab==='add'?' active':''}" onclick="switchAdminTab('add')">➕ Add Item</button>
    </div>
    <div class="admin-section${adminActiveTab==='items'?' active':''}" id="adminItems"></div>
    <div class="admin-section${adminActiveTab==='orders'?' active':''}" id="adminOrders"></div>
    <div class="admin-section${adminActiveTab==='settings'?' active':''}" id="adminSettings"></div>
    <div class="admin-section${adminActiveTab==='add'?' active':''}" id="adminAdd"></div>
  `;
  renderAdminItems();
  renderAdminOrders();
  renderAdminSettings();
  renderAdminAdd();
}

function doAdminLogin() {
  const pass = document.getElementById('adminPass').value;
  const adminPassword = localStorage.getItem('gt_adminpass') || 'goyal1234';
  if (pass === adminPassword) {
    adminLoggedIn = true;
    adminActiveTab = 'items';
    renderAdminBody();
  } else {
    showToast('⚠ Incorrect password', 'error');
  }
}

function switchAdminTab(tab) {
  adminActiveTab = tab;
  document.querySelectorAll('.admin-tab').forEach(t=>t.classList.remove('active'));
  document.querySelectorAll('.admin-section').forEach(s=>s.classList.remove('active'));
  event.currentTarget.classList.add('active');
  document.getElementById('admin'+tab.charAt(0).toUpperCase()+tab.slice(1)).classList.add('active');
}

function renderAdminItems() {
  const el = document.getElementById('adminItems');
  if (!el) return;
  el.innerHTML = `
    <p style="font-size:13px;color:var(--text-light);margin-bottom:14px">Edit prices and quantities for each item. Click Save after changes.</p>
    <div class="item-manager-grid">
      ${products.map(p=>`
        <div class="admin-item-row">
          <img class="admin-item-img" src="${p.images[0]}" alt="${p.name}"/>
          <div class="admin-item-info">
            <div class="admin-item-name">${p.name}</div>
            <div class="admin-item-cat">${p.cat} · ${p.unit}</div>
          </div>
          <div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap">
            <div>
              <div style="font-size:11px;color:var(--text-light);margin-bottom:2px">Price (₹)</div>
              <input class="admin-item-price" id="price_${p.id}" value="${p.price}" type="number" min="0" step="0.5"/>
            </div>
            <div>
              <div style="font-size:11px;color:var(--text-light);margin-bottom:2px">Stock</div>
              <input class="admin-item-qty" id="qty_${p.id}" value="${p.qty}" type="number" min="0" max="1000"/>
            </div>
            <button class="save-item-btn" onclick="saveItem(${p.id})">Save</button>
          </div>
        </div>`).join('')}
    </div>`;
}

function saveItem(id) {
  const p = products.find(pr=>pr.id===id);
  const priceEl = document.getElementById('price_'+id);
  const qtyEl = document.getElementById('qty_'+id);
  if (!p || !priceEl || !qtyEl) return;
  const price = parseFloat(priceEl.value);
  const qty = parseInt(qtyEl.value);
  if (isNaN(price)||price<0||isNaN(qty)||qty<0||qty>1000) {
    showToast('⚠ Invalid values', 'error'); return;
  }
  p.price = price;
  p.qty = qty;
  save();
  renderProducts();
  showToast(`✓ ${p.name} updated`, 'success');
}

function renderAdminOrders() {
  const el = document.getElementById('adminOrders');
  if (!el) return;
  if (!orders.length) {
    el.innerHTML = '<div class="empty-state" style="padding:32px 0"><div class="empty-icon">📋</div><div class="empty-title">No orders yet</div></div>'; return;
  }
  el.innerHTML = orders.map(o=>`
    <div class="order-card">
      <div class="order-card-header">
        <div>
          <div class="order-id">${o.id}</div>
          <div class="order-date">${new Date(o.date).toLocaleString('en-IN')}</div>
        </div>
        <div class="order-status${o.status==='Confirmed'?' confirmed':''}">${o.status}</div>
      </div>
      <div class="order-customer">${o.customer.name} · ${o.customer.phone}</div>
      <div style="font-size:12px;color:var(--text-light)">${o.customer.email}</div>
      <div style="font-size:12px;color:var(--text-light);margin-top:2px">📍 ${o.customer.address}</div>
      <div class="order-items-list">${o.items.map(i=>`${i.name} ×${i.qty}`).join(' | ')}</div>
      <div style="display:flex;justify-content:space-between;align-items:center">
        <div>
          <div class="order-total">₹${o.total.toLocaleString('en-IN')}</div>
          <div style="font-size:12px;color:var(--text-light)">via ${o.payment.method.toUpperCase()}${o.payment.utr?' · UTR: '+o.payment.utr:''}</div>
        </div>
        ${o.status!=='Confirmed'?`<button class="confirm-order-btn" onclick="confirmOrder('${o.id}')">Confirm Order</button>`:'<span style="color:var(--green);font-size:13px;font-weight:700">✓ Confirmed</span>'}
      </div>
    </div>`).join('');
}

function confirmOrder(id) {
  const o = orders.find(or=>or.id===id);
  if (o) { o.status='Confirmed'; save(); renderAdminOrders(); showToast('✓ Order confirmed','success'); }
}

function renderAdminSettings() {
  const el = document.getElementById('adminSettings');
  if (!el) return;
  el.innerHTML = `
    <div class="settings-grid">
      <div class="settings-card">
        <h4>🏪 Store Info</h4>
        <div class="form-group"><div class="form-label">Store Name</div>
          <input class="form-input" id="s_name" value="${settings.storeName}"/></div>
        <div class="form-group"><div class="form-label">Owner Name</div>
          <input class="form-input" id="s_owner" value="${settings.ownerName}"/></div>
        <div class="form-group"><div class="form-label">Owner Email</div>
          <input class="form-input" id="s_email" value="${settings.ownerEmail}"/></div>
        <div class="form-group"><div class="form-label">Owner Phone</div>
          <input class="form-input" id="s_phone" value="${settings.ownerPhone}"/></div>
      </div>
      <div class="settings-card">
        <h4>💳 Payment & Delivery</h4>
        <div class="form-group"><div class="form-label">UPI ID</div>
          <input class="form-input" id="s_upi" value="${settings.upiId}"/></div>
        <div class="form-group"><div class="form-label">Delivery Charge (₹)</div>
          <input class="form-input" id="s_del" value="${settings.deliveryCharge}" type="number"/></div>
        <div class="form-group"><div class="form-label">Free Delivery Above (₹)</div>
          <input class="form-input" id="s_free" value="${settings.freeDeliveryAbove}" type="number"/></div>
        <div class="form-group"><div class="form-label">Admin Password</div>
          <input class="form-input" id="s_pass" placeholder="Change password" type="password"/></div>
      </div>
    </div>
    <button class="checkout-btn" style="margin-top:16px" onclick="saveSettings()">💾 Save Settings</button>
  `;
}

function saveSettings() {
  settings.storeName = document.getElementById('s_name').value.trim() || settings.storeName;
  settings.ownerName = document.getElementById('s_owner').value.trim() || settings.ownerName;
  settings.ownerEmail = document.getElementById('s_email').value.trim() || settings.ownerEmail;
  settings.ownerPhone = document.getElementById('s_phone').value.trim() || settings.ownerPhone;
  settings.upiId = document.getElementById('s_upi').value.trim() || settings.upiId;
  settings.deliveryCharge = parseInt(document.getElementById('s_del').value)||settings.deliveryCharge;
  settings.freeDeliveryAbove = parseInt(document.getElementById('s_free').value)||settings.freeDeliveryAbove;
  const newPass = document.getElementById('s_pass').value;
  if (newPass) localStorage.setItem('gt_adminpass', newPass);
  save();
  showToast('✓ Settings saved', 'success');
}

function renderAdminAdd() {
  const el = document.getElementById('adminAdd');
  if (!el) return;
  el.innerHTML = `
    <p style="font-size:13px;color:var(--text-light);margin-bottom:16px">Add a new product to your store. You can add up to 5 image URLs.</p>
    <div class="form-row">
      <div class="form-group"><div class="form-label">Product Name *</div>
        <input class="form-input" id="na_name" placeholder="e.g. Premium Basmati Rice"/></div>
      <div class="form-group"><div class="form-label">Category *</div>
        <select class="form-select" id="na_cat">
          ${CATEGORIES.filter(c=>c!=='All').map(c=>`<option value="${c}">${c}</option>`).join('')}
        </select></div>
    </div>
    <div class="form-row">
      <div class="form-group"><div class="form-label">Price (₹) *</div>
        <input class="form-input" id="na_price" placeholder="e.g. 120" type="number" min="0"/></div>
      <div class="form-group"><div class="form-label">Unit *</div>
        <input class="form-input" id="na_unit" placeholder="e.g. kg, litre, piece"/></div>
    </div>
    <div class="form-row">
      <div class="form-group"><div class="form-label">Stock Quantity *</div>
        <input class="form-input" id="na_qty" placeholder="Max 1000" type="number" min="0" max="1000"/></div>
    </div>
    <div class="form-group"><div class="form-label">Description</div>
      <textarea class="form-textarea" id="na_desc" placeholder="Product description..."></textarea></div>
    <div style="font-weight:600;font-size:14px;margin-bottom:10px">Product Images (up to 5 URLs)</div>
    ${[1,2,3,4,5].map(i=>`
      <div class="form-group"><div class="form-label">Image URL ${i}${i===1?' *':' (optional)'}</div>
        <input class="form-input" id="na_img${i}" placeholder="https://..."/></div>`).join('')}
    <button class="checkout-btn" onclick="addNewProduct()">➕ Add Product</button>
  `;
}

function addNewProduct() {
  const name = document.getElementById('na_name').value.trim();
  const cat = document.getElementById('na_cat').value;
  const price = parseFloat(document.getElementById('na_price').value);
  const unit = document.getElementById('na_unit').value.trim();
  const qty = parseInt(document.getElementById('na_qty').value);
  const desc = document.getElementById('na_desc').value.trim();
  if (!name||!cat||isNaN(price)||price<0||!unit||isNaN(qty)||qty<0) {
    showToast('⚠ Fill all required fields', 'error'); return;
  }
  if (products.length >= 500) { showToast('⚠ Max 500 products reached', 'error'); return; }
  const images = [1,2,3,4,5]
    .map(i=>document.getElementById('na_img'+i).value.trim())
    .filter(Boolean);
  if (!images.length) images.push(PLACEHOLDER_IMGS[Math.floor(Math.random()*PLACEHOLDER_IMGS.length)]);
  const newId = Math.max(...products.map(p=>p.id), 0)+1;
  products.push({ id:newId, name, cat, price, unit, qty:Math.min(qty,1000), desc, images });
  save();
  renderProducts();
  renderAdminItems();
  showToast(`✓ ${name} added`, 'success');
  // clear form
  ['na_name','na_price','na_unit','na_qty','na_desc','na_img1','na_img2','na_img3','na_img4','na_img5']
    .forEach(id=>{ const el=document.getElementById(id); if(el)el.value=''; });
}

// ═══════════════════════════════════════════
//  MODAL HELPERS
// ═══════════════════════════════════════════
function openModal(id) {
  document.getElementById(id).classList.add('open');
  document.body.style.overflow = 'hidden';
}
function closeModal(id) {
  document.getElementById(id).classList.remove('open');
  document.body.style.overflow = '';
}
document.querySelectorAll('.modal-overlay').forEach(overlay=>{
  overlay.addEventListener('click', e=>{ if(e.target===overlay) closeModal(overlay.id); });
});

// ═══════════════════════════════════════════
//  TOAST
// ═══════════════════════════════════════════
let toastTimer;
function showToast(msg, type='') {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.className = `toast show${type?' '+type:''}`;
  clearTimeout(toastTimer);
  toastTimer = setTimeout(()=>t.classList.remove('show'), 3000);
}

// ═══════════════════════════════════════════
//  INIT
// ═══════════════════════════════════════════
renderFilters();
renderProducts();
updateCartBadge();
</script>
</body>
</html>