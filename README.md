<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>EliteUsher Co. — Premium Event Ushering Staff</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=Jost:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
/* ============================================
   ROOT & DESIGN TOKENS
   ============================================ */
:root {
  --gold: #C9A84C;
  --gold-light: #E8C97A;
  --gold-pale: #F5EDD6;
  --black: #0D0D0D;
  --charcoal: #1A1A1A;
  --dark: #111111;
  --white: #FAFAF8;
  --off-white: #F2EFE9;
  --muted: #7A7570;
  --border: rgba(201,168,76,0.25);
  --border-light: rgba(201,168,76,0.12);

  --font-display: 'Cormorant Garamond', Georgia, serif;
  --font-body: 'Jost', sans-serif;

  --transition: 0.35s cubic-bezier(0.4, 0, 0.2, 1);
  --radius: 2px;
  --max-w: 1200px;
}

/* ============================================
   RESET & BASE
   ============================================ */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; font-size: 16px; }
body {
  font-family: var(--font-body);
  background: var(--white);
  color: var(--charcoal);
  line-height: 1.7;
  overflow-x: hidden;
}
img { max-width: 100%; display: block; }
a { color: inherit; text-decoration: none; }
button, input, select, textarea { font-family: var(--font-body); }

/* ============================================
   TYPOGRAPHY SCALE
   ============================================ */
.display { font-family: var(--font-display); font-weight: 300; line-height: 1.1; }
.display-xl { font-size: clamp(3rem, 7vw, 6rem); }
.display-lg { font-size: clamp(2.2rem, 5vw, 4rem); }
.display-md { font-size: clamp(1.8rem, 3.5vw, 2.8rem); }
.display-sm { font-size: clamp(1.4rem, 2.5vw, 2rem); }

.label {
  font-family: var(--font-body);
  font-size: 0.7rem;
  font-weight: 600;
  letter-spacing: 0.25em;
  text-transform: uppercase;
  color: var(--gold);
}
.body-lg { font-size: 1.1rem; line-height: 1.8; }
.body-sm { font-size: 0.9rem; }
.muted { color: var(--muted); }

/* ============================================
   UTILITIES
   ============================================ */
.container { max-width: var(--max-w); margin: 0 auto; padding: 0 clamp(1.5rem, 5vw, 4rem); }
.section { padding: clamp(5rem, 10vw, 8rem) 0; }
.section--dark { background: var(--dark); color: var(--white); }
.section--charcoal { background: var(--charcoal); color: var(--white); }
.section--cream { background: var(--off-white); }
.section--gold-pale { background: var(--gold-pale); }

.flex { display: flex; }
.grid { display: grid; }
.gap-sm { gap: 1rem; }
.gap-md { gap: 2rem; }
.gap-lg { gap: 3rem; }

.text-center { text-align: center; }
.text-gold { color: var(--gold); }

/* Gold divider ornament */
.ornament {
  display: flex;
  align-items: center;
  gap: 1rem;
  justify-content: center;
  margin: 1.5rem 0;
}
.ornament::before, .ornament::after {
  content: '';
  flex: 1;
  max-width: 80px;
  height: 1px;
  background: linear-gradient(to right, transparent, var(--gold));
}
.ornament::after { background: linear-gradient(to left, transparent, var(--gold)); }
.ornament-icon { color: var(--gold); font-size: 0.9rem; }

/* ============================================
   BUTTONS
   ============================================ */
.btn {
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  font-family: var(--font-body);
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  padding: 1rem 2.2rem;
  border: none;
  cursor: pointer;
  transition: var(--transition);
  position: relative;
  overflow: hidden;
}
.btn::before {
  content: '';
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s;
}
.btn:hover::before { opacity: 1; }

.btn-gold {
  background: var(--gold);
  color: var(--black);
}
.btn-gold::before { background: var(--gold-light); }
.btn-gold:hover { transform: translateY(-2px); box-shadow: 0 12px 30px rgba(201,168,76,0.35); }

.btn-outline-gold {
  background: transparent;
  color: var(--gold);
  border: 1px solid var(--gold);
}
.btn-outline-gold::before { background: rgba(201,168,76,0.1); }
.btn-outline-gold:hover { transform: translateY(-2px); }

.btn-white {
  background: var(--white);
  color: var(--black);
}
.btn-white:hover { background: var(--gold-pale); transform: translateY(-2px); }

.btn-outline-white {
  background: transparent;
  color: var(--white);
  border: 1px solid rgba(255,255,255,0.5);
}
.btn-outline-white:hover { border-color: var(--gold); color: var(--gold); }

/* ============================================
   NAVIGATION
   ============================================ */
.nav {
  position: fixed;
  top: 0; left: 0; right: 0;
  z-index: 1000;
  padding: 1.5rem 0;
  transition: var(--transition);
}
.nav.scrolled {
  background: rgba(13,13,13,0.97);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  padding: 1rem 0;
  border-bottom: 1px solid var(--border-light);
}
.nav__inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.nav__logo {
  font-family: var(--font-display);
  font-size: 1.5rem;
  font-weight: 400;
  color: var(--white);
  letter-spacing: 0.05em;
}
.nav__logo span { color: var(--gold); }
.nav__links {
  display: flex;
  align-items: center;
  gap: 2.5rem;
  list-style: none;
}
.nav__links a {
  color: rgba(255,255,255,0.75);
  font-size: 0.75rem;
  font-weight: 500;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  transition: color 0.3s;
}
.nav__links a:hover { color: var(--gold); }
.nav__cta { margin-left: 1rem; }

/* Mobile nav */
.nav__hamburger {
  display: none;
  flex-direction: column;
  gap: 5px;
  cursor: pointer;
  padding: 0.5rem;
  background: none;
  border: none;
}
.nav__hamburger span {
  display: block;
  width: 24px;
  height: 1.5px;
  background: var(--white);
  transition: var(--transition);
}
.nav__mobile {
  display: none;
  position: fixed;
  inset: 0;
  background: var(--dark);
  z-index: 999;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 2.5rem;
}
.nav__mobile.open { display: flex; }
.nav__mobile a {
  font-family: var(--font-display);
  font-size: 2.5rem;
  color: var(--white);
  transition: color 0.3s;
}
.nav__mobile a:hover { color: var(--gold); }
.nav__mobile-close {
  position: absolute;
  top: 2rem; right: 2rem;
  font-size: 2rem;
  color: var(--white);
  cursor: pointer;
  background: none;
  border: none;
  line-height: 1;
}

/* ============================================
   FLOATING BOOK NOW (Mobile)
   ============================================ */
.float-book {
  display: none;
  position: fixed;
  bottom: 1.5rem;
  left: 50%;
  transform: translateX(-50%);
  z-index: 900;
  white-space: nowrap;
  box-shadow: 0 8px 30px rgba(201,168,76,0.5);
}

/* WhatsApp float */
.float-wa {
  position: fixed;
  bottom: 1.5rem;
  right: 1.5rem;
  z-index: 900;
  width: 56px;
  height: 56px;
  background: #25D366;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 6px 20px rgba(37,211,102,0.4);
  transition: var(--transition);
}
.float-wa:hover { transform: scale(1.1); box-shadow: 0 10px 30px rgba(37,211,102,0.5); }
.float-wa svg { width: 28px; height: 28px; fill: white; }

/* ============================================
   HERO SECTION
   ============================================ */
.hero {
  min-height: 100vh;
  background: var(--dark);
  position: relative;
  display: flex;
  align-items: center;
  overflow: hidden;
}

/* Layered geometric background */
.hero__bg {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(ellipse 60% 80% at 70% 40%, rgba(201,168,76,0.08) 0%, transparent 70%),
    radial-gradient(ellipse 40% 60% at 20% 80%, rgba(201,168,76,0.05) 0%, transparent 60%),
    linear-gradient(135deg, #0D0D0D 0%, #1A1814 50%, #0D0D0D 100%);
}

/* Gold accent lines */
.hero__accent {
  position: absolute;
  right: 0;
  top: 0;
  bottom: 0;
  width: 40%;
  overflow: hidden;
  pointer-events: none;
}
.hero__accent::before {
  content: '';
  position: absolute;
  top: -20%;
  right: -10%;
  width: 100%;
  height: 140%;
  border: 1px solid rgba(201,168,76,0.12);
  transform: rotate(-8deg);
}
.hero__accent::after {
  content: '';
  position: absolute;
  top: 10%;
  right: 5%;
  width: 80%;
  height: 80%;
  border: 1px solid rgba(201,168,76,0.06);
  transform: rotate(-8deg);
}

.hero__grid-line {
  position: absolute;
  left: 0;
  top: 0;
  bottom: 0;
  width: 1px;
  background: linear-gradient(to bottom, transparent, rgba(201,168,76,0.2) 30%, rgba(201,168,76,0.2) 70%, transparent);
  margin-left: clamp(1.5rem, 5vw, 4rem);
}

.hero__content {
  position: relative;
  z-index: 1;
  padding: 10rem 0 6rem;
}
.hero__tag {
  display: inline-flex;
  align-items: center;
  gap: 0.8rem;
  margin-bottom: 2.5rem;
  opacity: 0;
  animation: fadeUp 0.8s 0.2s forwards;
}
.hero__tag-line {
  width: 40px;
  height: 1px;
  background: var(--gold);
}
.hero__headline {
  max-width: 700px;
  color: var(--white);
  margin-bottom: 1.5rem;
  opacity: 0;
  animation: fadeUp 0.8s 0.4s forwards;
}
.hero__headline em {
  font-style: italic;
  color: var(--gold);
}
.hero__sub {
  max-width: 480px;
  color: rgba(255,255,255,0.6);
  font-size: 1rem;
  margin-bottom: 3rem;
  opacity: 0;
  animation: fadeUp 0.8s 0.6s forwards;
}
.hero__actions {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  opacity: 0;
  animation: fadeUp 0.8s 0.8s forwards;
}
.hero__stats {
  display: flex;
  gap: 3rem;
  margin-top: 5rem;
  padding-top: 3rem;
  border-top: 1px solid rgba(255,255,255,0.08);
  flex-wrap: wrap;
  opacity: 0;
  animation: fadeUp 0.8s 1s forwards;
}
.hero__stat-num {
  font-family: var(--font-display);
  font-size: 2.5rem;
  font-weight: 300;
  color: var(--gold);
  line-height: 1;
}
.hero__stat-label {
  font-size: 0.75rem;
  color: rgba(255,255,255,0.5);
  letter-spacing: 0.1em;
  text-transform: uppercase;
  margin-top: 0.3rem;
}

/* Scroll indicator */
.hero__scroll {
  position: absolute;
  bottom: 2.5rem;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  opacity: 0;
  animation: fadeUp 0.8s 1.2s forwards;
}
.hero__scroll span {
  font-size: 0.65rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: rgba(255,255,255,0.4);
}
.hero__scroll-line {
  width: 1px;
  height: 40px;
  background: linear-gradient(to bottom, rgba(201,168,76,0.6), transparent);
  animation: scrollPulse 2s infinite;
}

/* ============================================
   SECTION INTRO PATTERN
   ============================================ */
.section-intro {
  max-width: 600px;
  margin: 0 auto 4rem;
  text-align: center;
}
.section-intro .display-lg { margin: 0.8rem 0 1.2rem; }

/* ============================================
   ABOUT / INTRO
   ============================================ */
.about__grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 5rem;
  align-items: center;
}
.about__visual {
  position: relative;
}
.about__visual-box {
  background: var(--gold-pale);
  aspect-ratio: 3/4;
  max-height: 520px;
  position: relative;
  overflow: hidden;
}
.about__visual-box::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, var(--gold-pale) 0%, rgba(201,168,76,0.1) 100%);
}
.about__visual-icon {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: var(--font-display);
  font-size: 8rem;
  font-weight: 300;
  color: rgba(201,168,76,0.2);
  letter-spacing: -0.05em;
}
.about__visual-frame {
  position: absolute;
  top: -1.5rem;
  right: -1.5rem;
  bottom: 1.5rem;
  left: 1.5rem;
  border: 1px solid var(--border);
  pointer-events: none;
}
.about__badge {
  position: absolute;
  bottom: 2rem;
  right: -2rem;
  background: var(--dark);
  color: var(--white);
  padding: 1.5rem;
  min-width: 160px;
}
.about__badge-num {
  font-family: var(--font-display);
  font-size: 2.8rem;
  color: var(--gold);
  line-height: 1;
}
.about__badge-text {
  font-size: 0.75rem;
  opacity: 0.7;
  letter-spacing: 0.05em;
}

.about__content .label { margin-bottom: 1rem; }
.about__content .display-lg { margin-bottom: 1.5rem; }
.about__content p { color: var(--muted); margin-bottom: 1.5rem; }
.about__features {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
  margin: 2rem 0;
  list-style: none;
}
.about__feature {
  display: flex;
  align-items: flex-start;
  gap: 0.6rem;
  font-size: 0.9rem;
}
.about__feature-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--gold);
  margin-top: 0.55rem;
  flex-shrink: 0;
}

/* ============================================
   SERVICES
   ============================================ */
.services__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5px;
  background: var(--border-light);
}
.service-card {
  background: var(--white);
  padding: 3rem 2.5rem;
  transition: var(--transition);
  position: relative;
  overflow: hidden;
}
.service-card::before {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 3px;
  background: var(--gold);
  transform: scaleX(0);
  transition: transform 0.4s;
}
.service-card:hover { background: var(--off-white); }
.service-card:hover::before { transform: scaleX(1); }
.service-card__num {
  font-family: var(--font-display);
  font-size: 4rem;
  color: rgba(201,168,76,0.15);
  line-height: 1;
  margin-bottom: 1rem;
}
.service-card__icon {
  font-size: 1.8rem;
  margin-bottom: 1.5rem;
}
.service-card__title {
  font-family: var(--font-display);
  font-size: 1.6rem;
  margin-bottom: 1rem;
  font-weight: 400;
}
.service-card__desc { color: var(--muted); font-size: 0.9rem; margin-bottom: 2rem; line-height: 1.8; }
.service-card__price {
  font-family: var(--font-display);
  font-size: 1.4rem;
  color: var(--gold);
  margin-bottom: 0.3rem;
}
.service-card__price-label { font-size: 0.7rem; letter-spacing: 0.1em; color: var(--muted); text-transform: uppercase; margin-bottom: 2rem; }
.service-card__link {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--gold);
  transition: gap 0.3s;
}
.service-card:hover .service-card__link { gap: 0.8rem; }

/* ============================================
   SERVICES PAGE — DETAILED
   ============================================ */
.service-detail {
  padding: 5rem 0;
  border-bottom: 1px solid var(--border-light);
}
.service-detail:last-of-type { border-bottom: none; }
.service-detail__grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: start;
}
.service-detail__grid.reverse { direction: rtl; }
.service-detail__grid.reverse > * { direction: ltr; }
.service-detail__visual {
  background: var(--off-white);
  aspect-ratio: 4/3;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: var(--font-display);
  font-size: 6rem;
  color: rgba(201,168,76,0.3);
  position: relative;
  overflow: hidden;
}
.service-detail__visual::after {
  content: '';
  position: absolute;
  inset: 1rem;
  border: 1px solid var(--border);
}
.service-detail__label { margin-bottom: 1rem; }
.service-detail__title { margin-bottom: 1.5rem; }
.service-detail__desc { color: var(--muted); margin-bottom: 2rem; }
.service-detail__includes {
  list-style: none;
  display: grid;
  gap: 0.8rem;
  margin-bottom: 2.5rem;
}
.service-detail__includes li {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  font-size: 0.9rem;
}
.service-detail__includes li::before {
  content: '✦';
  color: var(--gold);
  font-size: 0.6rem;
  flex-shrink: 0;
}
.service-detail__ideal {
  background: var(--gold-pale);
  padding: 1.2rem 1.5rem;
  border-left: 3px solid var(--gold);
  margin-bottom: 2rem;
  font-size: 0.9rem;
}
.service-detail__ideal strong { color: var(--gold); display: block; margin-bottom: 0.3rem; font-size: 0.75rem; letter-spacing: 0.1em; text-transform: uppercase; }

/* ============================================
   PRICING
   ============================================ */
.pricing__table {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
  margin-bottom: 4rem;
}
.pricing-card {
  border: 1px solid var(--border);
  padding: 3rem 2rem;
  text-align: center;
  position: relative;
  transition: var(--transition);
  background: var(--white);
}
.pricing-card.featured {
  background: var(--dark);
  color: var(--white);
  border-color: var(--gold);
  transform: scale(1.03);
}
.pricing-card.featured .pricing-card__desc { color: rgba(255,255,255,0.5); }
.pricing-card.featured .pricing-card__features li { color: rgba(255,255,255,0.8); }

.pricing-card__badge {
  position: absolute;
  top: -1px;
  left: 50%;
  transform: translateX(-50%);
  background: var(--gold);
  color: var(--black);
  font-size: 0.65rem;
  font-weight: 700;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  padding: 0.3rem 1rem;
}
.pricing-card__event { font-size: 0.7rem; letter-spacing: 0.2em; text-transform: uppercase; color: var(--gold); margin-bottom: 1rem; }
.pricing-card__name { font-family: var(--font-display); font-size: 1.8rem; margin-bottom: 0.5rem; }
.pricing-card__price {
  font-family: var(--font-display);
  font-size: 3.5rem;
  font-weight: 300;
  color: var(--gold);
  line-height: 1;
  margin: 1.5rem 0 0.5rem;
}
.pricing-card__currency { font-size: 1.2rem; vertical-align: super; }
.pricing-card__desc { font-size: 0.85rem; color: var(--muted); margin-bottom: 2rem; }
.pricing-card__features {
  list-style: none;
  text-align: left;
  display: grid;
  gap: 0.7rem;
  margin-bottom: 2.5rem;
}
.pricing-card__features li {
  font-size: 0.88rem;
  display: flex;
  align-items: center;
  gap: 0.7rem;
}
.pricing-card__features li::before {
  content: '✦';
  color: var(--gold);
  font-size: 0.55rem;
  flex-shrink: 0;
}
.pricing__note {
  background: var(--gold-pale);
  border: 1px solid var(--border);
  padding: 2rem;
  text-align: center;
  font-size: 0.9rem;
  max-width: 700px;
  margin: 0 auto;
}
.pricing__urgency {
  text-align: center;
  margin-top: 3rem;
}
.pricing__urgency p { color: var(--muted); margin-bottom: 1.5rem; }

/* ============================================
   TRUST / WHY US
   ============================================ */
.trust__grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1px;
  background: rgba(255,255,255,0.08);
}
.trust-item {
  padding: 3rem 2rem;
  text-align: center;
  border-right: 1px solid rgba(255,255,255,0.06);
}
.trust-item:last-child { border-right: none; }
.trust-item__icon {
  font-size: 2rem;
  margin-bottom: 1.5rem;
  display: block;
}
.trust-item__title {
  font-family: var(--font-display);
  font-size: 1.25rem;
  margin-bottom: 0.8rem;
  color: var(--gold);
}
.trust-item__desc { font-size: 0.88rem; color: rgba(255,255,255,0.55); line-height: 1.7; }

/* ============================================
   TESTIMONIALS
   ============================================ */
.testimonials__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
}
.testimonial-card {
  background: var(--white);
  border: 1px solid var(--border-light);
  padding: 2.5rem;
  position: relative;
  transition: var(--transition);
}
.testimonial-card:hover { border-color: var(--border); box-shadow: 0 20px 60px rgba(201,168,76,0.08); }
.testimonial-card__quote {
  font-family: var(--font-display);
  font-size: 4rem;
  color: var(--gold);
  line-height: 0.5;
  margin-bottom: 1.5rem;
}
.testimonial-card__text {
  font-size: 0.95rem;
  color: var(--charcoal);
  line-height: 1.8;
  margin-bottom: 2rem;
  font-style: italic;
}
.testimonial-card__stars { color: var(--gold); font-size: 0.75rem; margin-bottom: 1.2rem; letter-spacing: 0.1em; }
.testimonial-card__author { display: flex; align-items: center; gap: 1rem; }
.testimonial-card__avatar {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  background: var(--gold-pale);
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: var(--font-display);
  font-size: 1.2rem;
  color: var(--gold);
  flex-shrink: 0;
}
.testimonial-card__name { font-weight: 600; font-size: 0.9rem; }
.testimonial-card__role { font-size: 0.78rem; color: var(--muted); }

/* ============================================
   BOOKING FORM
   ============================================ */
.booking {
  background: var(--dark);
  position: relative;
  overflow: hidden;
}
.booking::before {
  content: '';
  position: absolute;
  top: 0; right: 0;
  width: 50%;
  height: 100%;
  background: radial-gradient(ellipse at 70% 30%, rgba(201,168,76,0.07) 0%, transparent 70%);
  pointer-events: none;
}
.booking__inner {
  display: grid;
  grid-template-columns: 1fr 1.5fr;
  gap: 6rem;
  align-items: start;
}
.booking__info { color: var(--white); }
.booking__info .label { margin-bottom: 1rem; }
.booking__info .display-lg { margin-bottom: 1.5rem; }
.booking__info p { color: rgba(255,255,255,0.55); margin-bottom: 3rem; }
.booking__trust {
  display: grid;
  gap: 1.2rem;
}
.booking__trust-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  font-size: 0.9rem;
  color: rgba(255,255,255,0.75);
}
.booking__trust-icon {
  width: 36px;
  height: 36px;
  border: 1px solid var(--border);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.9rem;
  flex-shrink: 0;
  color: var(--gold);
}

.booking__form {
  background: var(--charcoal);
  padding: 3rem;
  border: 1px solid var(--border-light);
  position: relative;
}
.booking__form::before {
  content: 'BOOKING FORM';
  position: absolute;
  top: -1px;
  left: 2rem;
  background: var(--gold);
  color: var(--black);
  font-size: 0.65rem;
  font-weight: 700;
  letter-spacing: 0.25em;
  padding: 0.3rem 1rem;
}
.form__grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.2rem;
  margin-bottom: 1.2rem;
}
.form__group { display: flex; flex-direction: column; gap: 0.5rem; }
.form__group.full { grid-column: 1 / -1; }
.form__label {
  font-size: 0.7rem;
  font-weight: 600;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: rgba(255,255,255,0.6);
}
.form__input {
  background: rgba(255,255,255,0.05);
  border: 1px solid rgba(255,255,255,0.1);
  color: var(--white);
  padding: 0.9rem 1.1rem;
  font-size: 0.95rem;
  transition: var(--transition);
  outline: none;
  appearance: none;
  -webkit-appearance: none;
}
.form__input:focus {
  border-color: var(--gold);
  background: rgba(201,168,76,0.05);
  box-shadow: 0 0 0 3px rgba(201,168,76,0.1);
}
.form__input::placeholder { color: rgba(255,255,255,0.3); }
select.form__input option { background: var(--charcoal); color: var(--white); }
.form__input--textarea { resize: vertical; min-height: 100px; }
.form__submit {
  width: 100%;
  margin-top: 0.8rem;
  padding: 1.2rem;
  font-size: 0.8rem;
  justify-content: center;
}
.form__note {
  text-align: center;
  font-size: 0.8rem;
  color: rgba(255,255,255,0.4);
  margin-top: 1rem;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.4rem;
}

/* ============================================
   CONTACT
   ============================================ */
.contact__grid {
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 5rem;
}
.contact__info .label { margin-bottom: 1rem; }
.contact__info .display-lg { margin-bottom: 1.5rem; }
.contact__info p { color: var(--muted); margin-bottom: 2.5rem; }
.contact__items { display: grid; gap: 1.5rem; margin-bottom: 3rem; }
.contact__item {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
}
.contact__item-icon {
  width: 44px;
  height: 44px;
  border: 1px solid var(--border);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  font-size: 1rem;
  color: var(--gold);
}
.contact__item-label { font-size: 0.7rem; letter-spacing: 0.15em; text-transform: uppercase; color: var(--gold); margin-bottom: 0.2rem; }
.contact__item-val { font-size: 0.95rem; }
.contact__social { display: flex; gap: 1rem; }
.contact__social-link {
  width: 40px;
  height: 40px;
  border: 1px solid var(--border);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1rem;
  transition: var(--transition);
}
.contact__social-link:hover { background: var(--gold); border-color: var(--gold); color: var(--black); }
.contact__wa {
  display: inline-flex;
  align-items: center;
  gap: 0.8rem;
  background: #25D366;
  color: white;
  padding: 0.9rem 1.8rem;
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  transition: var(--transition);
  margin-bottom: 2rem;
}
.contact__wa:hover { background: #20BA5A; transform: translateY(-2px); }

.contact__form {
  background: var(--off-white);
  padding: 3rem;
  border: 1px solid var(--border-light);
}
.contact__form .form__input {
  background: var(--white);
  border-color: rgba(0,0,0,0.1);
  color: var(--charcoal);
}
.contact__form .form__input:focus {
  border-color: var(--gold);
  background: var(--white);
  box-shadow: 0 0 0 3px rgba(201,168,76,0.1);
}
.contact__form .form__input::placeholder { color: rgba(0,0,0,0.35); }
.contact__form .form__label { color: var(--charcoal); opacity: 0.6; }

/* ============================================
   FINAL CTA BANNER
   ============================================ */
.cta-banner {
  background: var(--gold);
  padding: 5rem 0;
  text-align: center;
  position: relative;
  overflow: hidden;
}
.cta-banner::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -20%;
  width: 60%;
  height: 200%;
  background: rgba(255,255,255,0.05);
  transform: rotate(-15deg);
}
.cta-banner__label { color: rgba(0,0,0,0.5); margin-bottom: 1rem; }
.cta-banner .display-lg { color: var(--black); margin-bottom: 1rem; }
.cta-banner p { color: rgba(0,0,0,0.65); max-width: 500px; margin: 0 auto 2.5rem; }
.cta-banner__actions { display: flex; gap: 1rem; justify-content: center; flex-wrap: wrap; }

/* ============================================
   FOOTER
   ============================================ */
.footer {
  background: var(--black);
  color: rgba(255,255,255,0.5);
  padding: 4rem 0 2rem;
}
.footer__grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1fr;
  gap: 3rem;
  margin-bottom: 3rem;
}
.footer__brand .nav__logo { display: block; margin-bottom: 1rem; }
.footer__brand p { font-size: 0.88rem; line-height: 1.8; }
.footer__heading {
  font-size: 0.7rem;
  font-weight: 600;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--gold);
  margin-bottom: 1.2rem;
}
.footer__links { list-style: none; display: grid; gap: 0.7rem; }
.footer__links a {
  font-size: 0.88rem;
  color: rgba(255,255,255,0.5);
  transition: color 0.3s;
}
.footer__links a:hover { color: var(--gold); }
.footer__bottom {
  border-top: 1px solid rgba(255,255,255,0.06);
  padding-top: 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.8rem;
  gap: 1rem;
  flex-wrap: wrap;
}
.footer__bottom a:hover { color: var(--gold); }

/* ============================================
   PAGE NAVIGATION TABS
   ============================================ */
.page-tabs {
  position: fixed;
  top: 0; left: 0; right: 0;
  z-index: 2000;
}
.page-tabs__bar {
  background: rgba(13,13,13,0.98);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--border-light);
}

/* ============================================
   PAGE SYSTEM
   ============================================ */
.page { display: none; }
.page.active { display: block; }
.page-hero {
  padding-top: 8rem;
  padding-bottom: 4rem;
  background: var(--dark);
  text-align: center;
  color: var(--white);
  position: relative;
  overflow: hidden;
}
.page-hero::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse at 50% 60%, rgba(201,168,76,0.08) 0%, transparent 70%);
}
.page-hero .label { margin-bottom: 1rem; }
.page-hero .display-lg { color: var(--white); margin-bottom: 1rem; }
.page-hero p { color: rgba(255,255,255,0.55); max-width: 500px; margin: 0 auto; }

/* ============================================
   ANIMATIONS
   ============================================ */
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(24px); }
  to   { opacity: 1; transform: translateY(0); }
}
@keyframes scrollPulse {
  0%, 100% { opacity: 0.4; }
  50% { opacity: 1; }
}

.fade-in {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.7s ease, transform 0.7s ease;
}
.fade-in.visible { opacity: 1; transform: none; }

/* Stagger children */
.stagger-children > * {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}
.stagger-children.visible > *:nth-child(1) { opacity: 1; transform: none; transition-delay: 0s; }
.stagger-children.visible > *:nth-child(2) { opacity: 1; transform: none; transition-delay: 0.1s; }
.stagger-children.visible > *:nth-child(3) { opacity: 1; transform: none; transition-delay: 0.2s; }
.stagger-children.visible > *:nth-child(4) { opacity: 1; transform: none; transition-delay: 0.3s; }

/* ============================================
   RESPONSIVE
   ============================================ */
@media (max-width: 1024px) {
  .about__grid { grid-template-columns: 1fr; gap: 3rem; }
  .about__badge { right: 0; }
  .about__visual-box { max-height: 350px; }
  .services__grid { grid-template-columns: 1fr; }
  .service-detail__grid { grid-template-columns: 1fr; }
  .service-detail__grid.reverse { direction: ltr; }
  .pricing__table { grid-template-columns: 1fr; max-width: 420px; margin: 0 auto 3rem; }
  .pricing-card.featured { transform: none; }
  .trust__grid { grid-template-columns: repeat(2, 1fr); }
  .testimonials__grid { grid-template-columns: 1fr; max-width: 540px; margin: 0 auto; }
  .booking__inner { grid-template-columns: 1fr; gap: 3rem; }
  .contact__grid { grid-template-columns: 1fr; }
  .footer__grid { grid-template-columns: 1fr 1fr; }
}

@media (max-width: 768px) {
  .nav__links, .nav__cta { display: none; }
  .nav__hamburger { display: flex; }
  .float-book { display: inline-flex; }
  .float-wa { bottom: 5rem; }
  .form__grid { grid-template-columns: 1fr; }
  .trust__grid { grid-template-columns: 1fr; }
  .footer__grid { grid-template-columns: 1fr; }
  .cta-banner__actions { flex-direction: column; align-items: center; }
  .hero__stats { gap: 2rem; }
  .booking__form { padding: 2rem; }
  .contact__form { padding: 2rem; }
}
</style>
</head>
<body>

<!-- ============================================
     NAVIGATION
     ============================================ -->
<nav class="nav" id="nav">
  <div class="container">
    <div class="nav__inner">
      <a href="#" class="nav__logo" onclick="showPage('home')">Elite<span>Usher</span></a>
      <ul class="nav__links">
        <li><a href="#" onclick="showPage('home')">Home</a></li>
        <li><a href="#" onclick="showPage('services')">Services</a></li>
        <li><a href="#" onclick="showPage('pricing')">Pricing</a></li>
        <li><a href="#" onclick="showPage('contact')">Contact</a></li>
      </ul>
      <a href="#" class="btn btn-gold nav__cta" onclick="showPage('booking')">Book Now</a>
      <button class="nav__hamburger" onclick="openMobile()" aria-label="Menu">
        <span></span><span></span><span></span>
      </button>
    </div>
  </div>
</nav>

<!-- Mobile Nav -->
<div class="nav__mobile" id="mobileNav">
  <button class="nav__mobile-close" onclick="closeMobile()">×</button>
  <a href="#" onclick="showPage('home');closeMobile()">Home</a>
  <a href="#" onclick="showPage('services');closeMobile()">Services</a>
  <a href="#" onclick="showPage('pricing');closeMobile()">Pricing</a>
  <a href="#" onclick="showPage('booking');closeMobile()">Book Now</a>
  <a href="#" onclick="showPage('contact');closeMobile()">Contact</a>
</div>

<!-- Floating Book Now (mobile) -->
<a href="#" class="btn btn-gold float-book" onclick="showPage('booking')">
  ✦ Book Ushering Staff
</a>

<!-- WhatsApp Float -->
<a href="https://wa.me/2348000000000" target="_blank" class="float-wa" title="Chat on WhatsApp">
  <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
    <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
  </svg>
</a>

<!-- ============================================
     PAGE: HOME
     ============================================ -->
<div class="page active" id="page-home">

  <!-- HERO -->
  <section class="hero">
    <div class="hero__bg"></div>
    <div class="hero__accent"></div>
    <div class="hero__grid-line"></div>
    <div class="container">
      <div class="hero__content">
        <div class="hero__tag">
          <span class="hero__tag-line"></span>
          <span class="label">Premium Event Staffing</span>
        </div>
        <h1 class="display display-xl hero__headline">
          Every Great Event<br>Deserves <em>Exceptional</em><br>Ushers
        </h1>
        <p class="hero__sub">
          Professionally trained, elegantly presented ushering staff for weddings, birthdays, and corporate events that demand nothing less than perfection.
        </p>
        <div class="hero__actions">
          <a href="#" class="btn btn-gold" onclick="showPage('booking')">Book Ushering Staff Now</a>
          <a href="#" class="btn btn-outline-white" onclick="showPage('services')">View Services</a>
        </div>
        <div class="hero__stats">
          <div>
            <div class="hero__stat-num">100+</div>
            <div class="hero__stat-label">Events Handled</div>
          </div>
          <div>
            <div class="hero__stat-num">500+</div>
            <div class="hero__stat-label">Satisfied Clients</div>
          </div>
          <div>
            <div class="hero__stat-num">98%</div>
            <div class="hero__stat-label">Client Retention</div>
          </div>
          <div>
            <div class="hero__stat-num">5★</div>
            <div class="hero__stat-label">Average Rating</div>
          </div>
        </div>
      </div>
    </div>
    <div class="hero__scroll">
      <span>Scroll</span>
      <div class="hero__scroll-line"></div>
    </div>
  </section>

  <!-- ABOUT -->
  <section class="section">
    <div class="container">
      <div class="about__grid">
        <div class="about__visual fade-in">
          <div class="about__visual-box">
            <div class="about__visual-icon">EU</div>
          </div>
          <div class="about__visual-frame"></div>
          <div class="about__badge">
            <div class="about__badge-num">7+</div>
            <div class="about__badge-text">Years of Excellence</div>
          </div>
        </div>
        <div class="about__content fade-in">
          <span class="label">About EliteUsher Co.</span>
          <h2 class="display display-lg">We Set the Standard for <em>Event Excellence</em></h2>
          <p>EliteUsher Co. is Nigeria's premier event ushering staffing agency. We provide meticulously trained, impeccably dressed, and professionally composed ushers who elevate every event they serve.</p>
          <p>From intimate birthday celebrations to grand corporate conferences, our team understands that the first impression your guests receive sets the tone for everything that follows.</p>
          <ul class="about__features">
            <li class="about__feature"><span class="about__feature-dot"></span>Trained & certified ushers</li>
            <li class="about__feature"><span class="about__feature-dot"></span>On-time arrival guaranteed</li>
            <li class="about__feature"><span class="about__feature-dot"></span>Uniform & branded attire</li>
            <li class="about__feature"><span class="about__feature-dot"></span>Event coordination support</li>
            <li class="about__feature"><span class="about__feature-dot"></span>Guest management experts</li>
            <li class="about__feature"><span class="about__feature-dot"></span>Discreet & professional</li>
          </ul>
          <a href="#" class="btn btn-gold" onclick="showPage('booking')">Secure Your Ushers Today</a>
        </div>
      </div>
    </div>
  </section>

  <!-- SERVICES PREVIEW -->
  <section class="section section--cream">
    <div class="container">
      <div class="section-intro fade-in">
        <span class="label">Our Services</span>
        <div class="ornament"><span class="ornament-icon">✦</span></div>
        <h2 class="display display-lg">Ushering for Every Occasion</h2>
        <p class="muted">Whether you're planning an intimate birthday or a 1,000-seat conference, we have the staff and the expertise to make it flawless.</p>
      </div>
      <div class="services__grid stagger-children">
        <div class="service-card">
          <div class="service-card__num">01</div>
          <div class="service-card__icon">🎂</div>
          <h3 class="service-card__title display display-sm">Birthday Ushering</h3>
          <p class="service-card__desc">Warm, elegant ushers who greet guests, manage seating, and ensure your birthday celebration runs without a hitch — so you can truly enjoy the moment.</p>
          <div class="service-card__price">₦900,000</div>
          <div class="service-card__price-label">Starting price</div>
          <a href="#" class="service-card__link" onclick="showPage('services')">Explore Service →</a>
        </div>
        <div class="service-card">
          <div class="service-card__num">02</div>
          <div class="service-card__icon">💍</div>
          <h3 class="service-card__title display display-sm">Wedding Ushering</h3>
          <p class="service-card__desc">Your wedding day deserves nothing short of perfection. Our trained wedding ushers coordinate guest flow, manage seating, and ensure the ceremony and reception proceed beautifully.</p>
          <div class="service-card__price">₦5,000,000</div>
          <div class="service-card__price-label">Starting price</div>
          <a href="#" class="service-card__link" onclick="showPage('services')">Explore Service →</a>
        </div>
        <div class="service-card">
          <div class="service-card__num">03</div>
          <div class="service-card__icon">🏢</div>
          <h3 class="service-card__title display display-sm">Conference Ushering</h3>
          <p class="service-card__desc">Corporate events demand precision, professionalism, and poise. Our conference ushers are trained in corporate etiquette and large-scale event logistics management.</p>
          <div class="service-card__price">₦7,000,000</div>
          <div class="service-card__price-label">Starting price</div>
          <a href="#" class="service-card__link" onclick="showPage('services')">Explore Service →</a>
        </div>
      </div>
    </div>
  </section>

  <!-- TRUST -->
  <section class="section section--dark">
    <div class="container">
      <div class="section-intro fade-in" style="color:var(--white)">
        <span class="label">Why Choose Us</span>
        <div class="ornament"><span class="ornament-icon">✦</span></div>
        <h2 class="display display-lg">Built on Trust. <em>Defined by Excellence.</em></h2>
      </div>
      <div class="trust__grid stagger-children">
        <div class="trust-item">
          <span class="trust-item__icon">⏱</span>
          <div class="trust-item__title">On-Time. Always.</div>
          <p class="trust-item__desc">We arrive early, set up on schedule, and are guest-ready before your first attendee walks through the door.</p>
        </div>
        <div class="trust-item">
          <span class="trust-item__icon">🎓</span>
          <div class="trust-item__title">Trained Professionals</div>
          <p class="trust-item__desc">Every usher undergoes rigorous training in hospitality, event protocol, guest relations, and emergency response.</p>
        </div>
        <div class="trust-item">
          <span class="trust-item__icon">👔</span>
          <div class="trust-item__title">Impeccable Presentation</div>
          <p class="trust-item__desc">Our ushers arrive in pristine, coordinated uniforms that complement your event's theme and aesthetic.</p>
        </div>
        <div class="trust-item">
          <span class="trust-item__icon">🤝</span>
          <div class="trust-item__title">Dedicated Support</div>
          <p class="trust-item__desc">From booking to event day, our team is available to coordinate, answer questions, and ensure everything goes perfectly.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- TESTIMONIALS -->
  <section class="section">
    <div class="container">
      <div class="section-intro fade-in">
        <span class="label">Client Testimonials</span>
        <div class="ornament"><span class="ornament-icon">✦</span></div>
        <h2 class="display display-lg">What Our Clients Say</h2>
      </div>
      <div class="testimonials__grid stagger-children">
        <div class="testimonial-card">
          <div class="testimonial-card__quote">"</div>
          <div class="testimonial-card__stars">★★★★★</div>
          <p class="testimonial-card__text">The EliteUsher team transformed our daughter's wedding. Every guest was attended to with grace and warmth. We received so many compliments specifically about the ushers. Absolutely worth every naira.</p>
          <div class="testimonial-card__author">
            <div class="testimonial-card__avatar">A</div>
            <div>
              <div class="testimonial-card__name">Mrs. Adaeze Okonkwo</div>
              <div class="testimonial-card__role">Mother of the Bride, Lagos</div>
            </div>
          </div>
        </div>
        <div class="testimonial-card">
          <div class="testimonial-card__quote">"</div>
          <div class="testimonial-card__stars">★★★★★</div>
          <p class="testimonial-card__text">We used EliteUsher Co. for our annual shareholders' conference with over 600 attendees. The coordination was seamless, the ushers were professional, and our CEO was extremely impressed. We've already re-booked.</p>
          <div class="testimonial-card__author">
            <div class="testimonial-card__avatar">T</div>
            <div>
              <div class="testimonial-card__name">Tunde Adeleke</div>
              <div class="testimonial-card__role">Head of Events, Zenith Holdings</div>
            </div>
          </div>
        </div>
        <div class="testimonial-card">
          <div class="testimonial-card__quote">"</div>
          <div class="testimonial-card__stars">★★★★★</div>
          <p class="testimonial-card__text">I booked EliteUsher for my 40th birthday and couldn't be happier. They arrived early, looked stunning, and made every guest feel like royalty. My party was the talk of the weekend. Thank you!</p>
          <div class="testimonial-card__author">
            <div class="testimonial-card__avatar">C</div>
            <div>
              <div class="testimonial-card__name">Chioma Nwosu</div>
              <div class="testimonial-card__role">Client, Abuja</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- PRICING HIGHLIGHTS -->
  <section class="section section--gold-pale">
    <div class="container">
      <div class="section-intro fade-in">
        <span class="label">Simple Pricing</span>
        <div class="ornament"><span class="ornament-icon">✦</span></div>
        <h2 class="display display-lg">Transparent Rates, <em>No Surprises</em></h2>
        <p class="muted">Clear, flat-rate pricing per event type. Custom packages available for larger requirements.</p>
      </div>
      <div class="pricing__table stagger-children" style="max-width:900px;margin:0 auto 2rem;">
        <div class="pricing-card">
          <div class="pricing-card__event">Birthday Events</div>
          <div class="pricing-card__name display display-md">Birthday</div>
          <div class="pricing-card__price"><span class="pricing-card__currency">₦</span>900K</div>
          <p class="pricing-card__desc">Professional ushers for private celebrations</p>
          <a href="#" class="btn btn-gold" style="width:100%;justify-content:center" onclick="showPage('booking')">Book Now</a>
        </div>
        <div class="pricing-card featured">
          <div class="pricing-card__badge">Most Popular</div>
          <div class="pricing-card__event">Wedding Ceremony</div>
          <div class="pricing-card__name display display-md">Wedding</div>
          <div class="pricing-card__price"><span class="pricing-card__currency">₦</span>5M</div>
          <p class="pricing-card__desc">Full-day ushering for your perfect wedding</p>
          <a href="#" class="btn btn-gold" style="width:100%;justify-content:center" onclick="showPage('booking')">Book Now</a>
        </div>
        <div class="pricing-card">
          <div class="pricing-card__event">Corporate Events</div>
          <div class="pricing-card__name display display-md">Conference</div>
          <div class="pricing-card__price"><span class="pricing-card__currency">₦</span>7M</div>
          <p class="pricing-card__desc">Elite corporate ushering for large-scale events</p>
          <a href="#" class="btn btn-gold" style="width:100%;justify-content:center" onclick="showPage('booking')">Book Now</a>
        </div>
      </div>
      <div class="text-center fade-in">
        <a href="#" class="btn btn-outline-gold" onclick="showPage('pricing')">View Full Pricing Details</a>
      </div>
    </div>
  </section>

  <!-- FINAL CTA -->
  <div class="cta-banner">
    <div class="container" style="position:relative">
      <span class="label cta-banner__label">Limited Availability</span>
      <h2 class="display display-lg">Secure Your Ushers Early.<br><em>Peak Dates Fill Fast.</em></h2>
      <p>Don't leave the first impression of your event to chance. Book EliteUsher Co. today and guarantee an unforgettable guest experience.</p>
      <div class="cta-banner__actions">
        <a href="#" class="btn btn-white" onclick="showPage('booking')">Book Ushering Staff Now</a>
        <a href="https://wa.me/2348000000000" target="_blank" class="btn btn-outline-gold" style="border-color:rgba(0,0,0,0.3);color:var(--black)">Chat on WhatsApp</a>
      </div>
    </div>
  </div>

</div><!-- /page-home -->

<!-- ============================================
     PAGE: SERVICES
     ============================================ -->
<div class="page" id="page-services">

  <div class="page-hero">
    <div class="container" style="position:relative">
      <span class="label">Our Services</span>
      <h1 class="display display-lg" style="margin:1rem 0">Premium Ushering <em>for Every Event</em></h1>
      <p>Explore what we offer — each package designed to deliver the highest standard of guest experience at your event.</p>
    </div>
  </div>

  <section class="section">
    <div class="container">

      <!-- Birthday -->
      <div class="service-detail fade-in">
        <div class="service-detail__grid">
          <div class="service-detail__visual">🎂</div>
          <div>
            <span class="label service-detail__label">Service 01</span>
            <h2 class="display display-lg service-detail__title">Birthday <em>Ushering</em></h2>
            <p class="service-detail__desc">Your birthday celebration is a milestone deserving full elegance. Our birthday ushers are warm, gracious, and expertly trained to handle guests at intimate gatherings or large celebrations — ensuring everyone feels welcomed from arrival to the very last toast.</p>
            <ul class="service-detail__includes">
              <li>Professionally dressed, uniformed ushers</li>
              <li>Guest reception and seating management</li>
              <li>Gift and token collection coordination</li>
              <li>Crowd flow and space management</li>
              <li>Coordination with event MC and venue</li>
              <li>Full-event coverage (arrival to close)</li>
            </ul>
            <div class="service-detail__ideal">
              <strong>Ideal For</strong>
              Birthday parties · Milestone celebrations · Private dinners · Surprise parties
            </div>
            <div style="display:flex;align-items:center;gap:2rem;flex-wrap:wrap;margin-bottom:2rem">
              <div>
                <div style="font-family:var(--font-display);font-size:2.5rem;color:var(--gold)">₦900,000</div>
                <div style="font-size:0.75rem;letter-spacing:0.1em;color:var(--muted);text-transform:uppercase">Starting price</div>
              </div>
              <a href="#" class="btn btn-gold" onclick="showPage('booking')">Book Birthday Ushers</a>
            </div>
          </div>
        </div>
      </div>

      <!-- Wedding -->
      <div class="service-detail fade-in">
        <div class="service-detail__grid reverse">
          <div class="service-detail__visual">💍</div>
          <div>
            <span class="label service-detail__label">Service 02</span>
            <h2 class="display display-lg service-detail__title">Wedding <em>Ushering</em></h2>
            <p class="service-detail__desc">Your wedding day is once in a lifetime. Our wedding ushers understand the weight of that responsibility. From the ceremony aisle to the reception floor, we manage your guests with grace, elegance, and quiet efficiency — so your most important day unfolds exactly as you imagined it.</p>
            <ul class="service-detail__includes">
              <li>Pre-event briefing and coordination with event planner</li>
              <li>Ceremony guest seating and program distribution</li>
              <li>Reception guest direction and table management</li>
              <li>VIP guest escort and special attention</li>
              <li>Coordinated uniforms (matches your colour theme)</li>
              <li>Full day coverage — ceremony through reception</li>
              <li>Emergency response and guest issue management</li>
            </ul>
            <div class="service-detail__ideal">
              <strong>Ideal For</strong>
              Traditional weddings · Church ceremonies · Garden receptions · Hotel ballroom events
            </div>
            <div style="display:flex;align-items:center;gap:2rem;flex-wrap:wrap;margin-bottom:2rem">
              <div>
                <div style="font-family:var(--font-display);font-size:2.5rem;color:var(--gold)">₦5,000,000</div>
                <div style="font-size:0.75rem;letter-spacing:0.1em;color:var(--muted);text-transform:uppercase">Starting price</div>
              </div>
              <a href="#" class="btn btn-gold" onclick="showPage('booking')">Book Wedding Ushers</a>
            </div>
          </div>
        </div>
      </div>

      <!-- Conference -->
      <div class="service-detail fade-in">
        <div class="service-detail__grid">
          <div class="service-detail__visual">🏢</div>
          <div>
            <span class="label service-detail__label">Service 03</span>
            <h2 class="display display-lg service-detail__title">Conference <em>Ushering</em></h2>
            <p class="service-detail__desc">Corporate events demand a different calibre of professionalism. Our conference ushers are trained in corporate etiquette, crowd management, and multi-session event coordination. Whether it's a 100-seat boardroom summit or a 2,000-seat international conference, we deliver structured, polished service.</p>
            <ul class="service-detail__includes">
              <li>Accreditation desk management and badge verification</li>
              <li>Session hall management and seated allocation</li>
              <li>VIP and speaker escort services</li>
              <li>Q&A session microphone coordination</li>
              <li>Breakout session and room direction</li>
              <li>Multi-day event staffing available</li>
              <li>Branded corporate attire and lanyards</li>
              <li>Liaison with venue security and event team</li>
            </ul>
            <div class="service-detail__ideal">
              <strong>Ideal For</strong>
              Annual conferences · Product launches · Awards ceremonies · Summits · Trade shows · Corporate galas
            </div>
            <div style="display:flex;align-items:center;gap:2rem;flex-wrap:wrap;margin-bottom:2rem">
              <div>
                <div style="font-family:var(--font-display);font-size:2.5rem;color:var(--gold)">₦7,000,000</div>
                <div style="font-size:0.75rem;letter-spacing:0.1em;color:var(--muted);text-transform:uppercase">Starting price</div>
              </div>
              <a href="#" class="btn btn-gold" onclick="showPage('booking')">Book Conference Ushers</a>
            </div>
          </div>
        </div>
      </div>

    </div>
  </section>

  <!-- Trust bar -->
  <section class="section section--dark">
    <div class="container">
      <div class="trust__grid stagger-children">
        <div class="trust-item"><span class="trust-item__icon">⏱</span><div class="trust-item__title">On-Time Guaranteed</div><p class="trust-item__desc">We arrive before your first guest, every time.</p></div>
        <div class="trust-item"><span class="trust-item__icon">🎓</span><div class="trust-item__title">Trained Ushers</div><p class="trust-item__desc">Every team member is professionally trained and certified.</p></div>
        <div class="trust-item"><span class="trust-item__icon">📱</span><div class="trust-item__title">Fast Response</div><p class="trust-item__desc">We confirm your booking within 24 hours.</p></div>
        <div class="trust-item"><span class="trust-item__icon">100+</span><div class="trust-item__title">Events Completed</div><p class="trust-item__desc">Over 100 successful events across Nigeria.</p></div>
      </div>
    </div>
  </section>

  <div class="cta-banner">
    <div class="container" style="position:relative">
      <span class="label cta-banner__label">Book Today</span>
      <h2 class="display display-lg">Limited Availability.<br><em>Secure Your Date Now.</em></h2>
      <p>Peak dates — especially weekends and holiday periods — fill months in advance. Don't wait.</p>
      <div class="cta-banner__actions">
        <a href="#" class="btn btn-white" onclick="showPage('booking')">Book Ushering Staff Now</a>
        <a href="#" class="btn btn-outline-gold" style="border-color:rgba(0,0,0,0.3);color:var(--black)" onclick="showPage('contact')">Make an Enquiry</a>
      </div>
    </div>
  </div>

</div><!-- /page-services -->

<!-- ============================================
     PAGE: PRICING
     ============================================ -->
<div class="page" id="page-pricing">

  <div class="page-hero">
    <div class="container" style="position:relative">
      <span class="label">Pricing</span>
      <h1 class="display display-lg" style="margin:1rem 0">Clear Pricing.<br><em>Exceptional Value.</em></h1>
      <p>No hidden fees. No surprises. Just professional ushering at a rate that reflects our quality.</p>
    </div>
  </div>

  <section class="section">
    <div class="container">
      <div class="section-intro fade-in">
        <span class="label">Pricing Packages</span>
        <div class="ornament"><span class="ornament-icon">✦</span></div>
        <h2 class="display display-lg">Choose Your Package</h2>
        <p class="muted">Flat-rate pricing with customization available for larger or multi-day events.</p>
      </div>

      <div class="pricing__table stagger-children">
        <div class="pricing-card">
          <div class="pricing-card__event">For Celebrations</div>
          <div class="pricing-card__name display display-sm">Birthday Package</div>
          <div class="pricing-card__price"><span class="pricing-card__currency">₦</span>900,000</div>
          <p class="pricing-card__desc">Ideal for private birthday celebrations and milestone events</p>
          <ul class="pricing-card__features">
            <li>Uniformed professional ushers</li>
            <li>Guest reception & seating</li>
            <li>Gift coordination</li>
            <li>Crowd flow management</li>
            <li>Full event coverage</li>
            <li>Event coordinator liaison</li>
          </ul>
          <a href="#" class="btn btn-gold" style="width:100%;justify-content:center" onclick="showPage('booking')">Secure Your Date</a>
        </div>

        <div class="pricing-card featured">
          <div class="pricing-card__badge">Most Booked</div>
          <div class="pricing-card__event">For Weddings</div>
          <div class="pricing-card__name display display-sm">Wedding Package</div>
          <div class="pricing-card__price"><span class="pricing-card__currency">₦</span>5,000,000</div>
          <p class="pricing-card__desc">Full-day ushering coverage for ceremonies and receptions</p>
          <ul class="pricing-card__features">
            <li>Full day ushering coverage</li>
            <li>Ceremony & reception management</li>
            <li>VIP guest escort</li>
            <li>Theme-matched uniforms</li>
            <li>Program & gift coordination</li>
            <li>Pre-event briefing session</li>
            <li>Emergency response trained</li>
          </ul>
          <a href="#" class="btn btn-gold" style="width:100%;justify-content:center" onclick="showPage('booking')">Secure Your Date</a>
        </div>

        <div class="pricing-card">
          <div class="pricing-card__event">For Corporates</div>
          <div class="pricing-card__name display display-sm">Conference Package</div>
          <div class="pricing-card__price"><span class="pricing-card__currency">₦</span>7,000,000</div>
          <p class="pricing-card__desc">Premium corporate ushering for conferences and large events</p>
          <ul class="pricing-card__features">
            <li>Accreditation desk management</li>
            <li>Multi-hall coordination</li>
            <li>Speaker & VIP escort</li>
            <li>Mic coordination for Q&A</li>
            <li>Branded corporate attire</li>
            <li>Multi-day availability</li>
            <li>Security team liaison</li>
          </ul>
          <a href="#" class="btn btn-gold" style="width:100%;justify-content:center" onclick="showPage('booking')">Secure Your Date</a>
        </div>
      </div>

      <div class="pricing__note fade-in">
        <strong style="color:var(--gold);display:block;margin-bottom:0.5rem;font-size:0.75rem;letter-spacing:0.1em;text-transform:uppercase">Custom Packages Available</strong>
        All pricing shown is a base starting rate. For events exceeding standard guest counts, multi-day events, out-of-state bookings, or events requiring additional specialty services, we offer customized quotes. Contact us for a tailored package.
      </div>

      <div class="pricing__urgency fade-in">
        <p class="label" style="display:block;color:var(--gold);margin-bottom:1rem">⚠ Peak Date Alert</p>
        <p style="max-width:500px;margin:0 auto 1.5rem;color:var(--muted)">Fridays, Saturdays, and public holiday weekends are booked months in advance. Secure your ushers early to avoid disappointment.</p>
        <a href="#" class="btn btn-gold" onclick="showPage('booking')">✦ Secure Your Date Now</a>
      </div>

    </div>
  </section>

  <div class="cta-banner">
    <div class="container" style="position:relative">
      <span class="label cta-banner__label">Don't Wait</span>
      <h2 class="display display-lg"><em>Limited Availability</em> for<br>Peak Event Dates</h2>
      <p>Our team is in high demand. Secure your ushering staff today.</p>
      <div class="cta-banner__actions">
        <a href="#" class="btn btn-white" onclick="showPage('booking')">Book Now</a>
        <a href="#" class="btn btn-outline-gold" style="border-color:rgba(0,0,0,0.3);color:var(--black)" onclick="showPage('contact')">Ask a Question</a>
      </div>
    </div>
  </div>

</div><!-- /page-pricing -->

<!-- ============================================
     PAGE: BOOKING
     ============================================ -->
<div class="page" id="page-booking">

  <div class="page-hero">
    <div class="container" style="position:relative">
      <span class="label">Book Your Ushers</span>
      <h1 class="display display-lg" style="margin:1rem 0">Reserve Your<br><em>Elite Ushering Team</em></h1>
      <p>Fill in the details below and we'll confirm your booking within 24 hours. No deposit required to enquire.</p>
    </div>
  </div>

  <section class="section booking">
    <div class="container">
      <div class="booking__inner">
        <div class="booking__info fade-in">
          <span class="label">Why Book With Us</span>
          <h2 class="display display-lg">Your Event,<br><em>Our Excellence</em></h2>
          <p>From the moment you submit this form, our team begins working on your event. We confirm within 24 hours and assign a dedicated coordinator to your booking.</p>
          <div class="booking__trust">
            <div class="booking__trust-item">
              <div class="booking__trust-icon">⚡</div>
              <span>Confirmation within 24 hours of booking</span>
            </div>
            <div class="booking__trust-item">
              <div class="booking__trust-icon">🎓</div>
              <span>Every usher is trained & certified</span>
            </div>
            <div class="booking__trust-item">
              <div class="booking__trust-icon">⏱</div>
              <span>On-time arrival guaranteed — or we make it right</span>
            </div>
            <div class="booking__trust-item">
              <div class="booking__trust-icon">🔒</div>
              <span>Your information is private and secure</span>
            </div>
            <div class="booking__trust-item">
              <div class="booking__trust-icon">📞</div>
              <span>Direct support line for all confirmed bookings</span>
            </div>
          </div>
          <div style="margin-top:3rem;padding-top:2rem;border-top:1px solid rgba(255,255,255,0.08)">
            <p style="font-size:0.8rem;color:rgba(255,255,255,0.4);margin-bottom:1rem;text-transform:uppercase;letter-spacing:0.1em">Or reach us directly</p>
            <a href="https://wa.me/2348000000000" target="_blank" class="contact__wa" style="display:inline-flex">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="white"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
              Chat on WhatsApp
            </a>
          </div>
        </div>

        <div class="booking__form fade-in" id="bookingFormContainer">
          <div class="form__grid">
            <div class="form__group">
              <label class="form__label">Full Name *</label>
              <input type="text" class="form__input" placeholder="Your full name" id="b-name">
            </div>
            <div class="form__group">
              <label class="form__label">Phone Number *</label>
              <input type="tel" class="form__input" placeholder="+234 800 000 0000" id="b-phone">
            </div>
            <div class="form__group full">
              <label class="form__label">Email Address *</label>
              <input type="email" class="form__input" placeholder="yourname@email.com" id="b-email">
            </div>
            <div class="form__group full">
              <label class="form__label">Event Type *</label>
              <select class="form__input" id="b-type">
                <option value="" disabled selected>Select event type</option>
                <option value="birthday">Birthday Event — ₦900,000</option>
                <option value="wedding">Wedding — ₦5,000,000</option>
                <option value="conference">Conference / Corporate — ₦7,000,000</option>
                <option value="custom">Custom / Other (Let's discuss)</option>
              </select>
            </div>
            <div class="form__group">
              <label class="form__label">Event Date *</label>
              <input type="date" class="form__input" id="b-date">
            </div>
            <div class="form__group">
              <label class="form__label">Expected Guests</label>
              <select class="form__input" id="b-guests">
                <option value="" disabled selected>Number of guests</option>
                <option>Under 100</option>
                <option>100 – 300</option>
                <option>300 – 600</option>
                <option>600 – 1,000</option>
                <option>1,000+</option>
              </select>
            </div>
            <div class="form__group full">
              <label class="form__label">Event Location / Venue</label>
              <input type="text" class="form__input" placeholder="City, venue name or address" id="b-location">
            </div>
            <div class="form__group full">
              <label class="form__label">Additional Notes</label>
              <textarea class="form__input form__input--textarea" placeholder="Any special requirements, theme details, or questions…" id="b-notes"></textarea>
            </div>
          </div>
          <button class="btn btn-gold form__submit" onclick="submitBooking()">
            ✦ &nbsp;Confirm Booking Request
          </button>
          <p class="form__note">🔒 Your information is secure. We respond within 24 hours.</p>
        </div>

        <!-- Success state (hidden) -->
        <div id="bookingSuccess" style="display:none;background:var(--charcoal);border:1px solid var(--border);padding:3rem;text-align:center;color:var(--white)">
          <div style="font-size:3rem;margin-bottom:1.5rem">✦</div>
          <h3 class="display display-md" style="margin-bottom:1rem;color:var(--gold)">Booking Request Received!</h3>
          <p style="color:rgba(255,255,255,0.6);margin-bottom:2rem">Thank you. Our team will review your details and reach out within <strong style="color:var(--white)">24 hours</strong> to confirm your booking and discuss next steps.</p>
          <a href="https://wa.me/2348000000000" target="_blank" class="btn btn-gold">Follow Up on WhatsApp</a>
        </div>

      </div>
    </div>
  </section>

</div><!-- /page-booking -->

<!-- ============================================
     PAGE: CONTACT
     ============================================ -->
<div class="page" id="page-contact">

  <div class="page-hero">
    <div class="container" style="position:relative">
      <span class="label">Contact Us</span>
      <h1 class="display display-lg" style="margin:1rem 0">Get in <em>Touch</em></h1>
      <p>Have a question before booking? Our team is ready to assist. Reach us via the form, WhatsApp, or phone.</p>
    </div>
  </div>

  <section class="section">
    <div class="container">
      <div class="contact__grid">

        <div class="contact__info fade-in">
          <span class="label">Reach Us</span>
          <h2 class="display display-lg">We're Here to <em>Help You Plan</em></h2>
          <p>Whether you have questions about pricing, need advice on staffing numbers, or want to discuss a custom event — we're ready to assist. Reach out via any of the channels below.</p>

          <a href="https://wa.me/2348000000000" target="_blank" class="contact__wa">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="white"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
            Chat on WhatsApp
          </a>

          <div class="contact__items">
            <div class="contact__item">
              <div class="contact__item-icon">📞</div>
              <div>
                <div class="contact__item-label">Phone</div>
                <div class="contact__item-val">+234 800 000 0000</div>
              </div>
            </div>
            <div class="contact__item">
              <div class="contact__item-icon">✉</div>
              <div>
                <div class="contact__item-label">Email</div>
                <div class="contact__item-val">hello@eliteusher.com</div>
              </div>
            </div>
            <div class="contact__item">
              <div class="contact__item-icon">📍</div>
              <div>
                <div class="contact__item-label">Base Location</div>
                <div class="contact__item-val">Lagos, Nigeria (Nationwide Service)</div>
              </div>
            </div>
            <div class="contact__item">
              <div class="contact__item-icon">🕐</div>
              <div>
                <div class="contact__item-label">Response Time</div>
                <div class="contact__item-val">Within 24 hours on business days</div>
              </div>
            </div>
          </div>

          <div>
            <p style="font-size:0.7rem;letter-spacing:0.2em;text-transform:uppercase;color:var(--gold);margin-bottom:1rem">Follow Us</p>
            <div class="contact__social">
              <a href="#" class="contact__social-link" title="Instagram">📸</a>
              <a href="#" class="contact__social-link" title="Facebook">👍</a>
              <a href="#" class="contact__social-link" title="Twitter / X">𝕏</a>
              <a href="#" class="contact__social-link" title="LinkedIn">in</a>
            </div>
          </div>
        </div>

        <div class="contact__form fade-in">
          <div style="margin-bottom:2rem">
            <span class="label" style="display:block;margin-bottom:0.5rem">Send Us a Message</span>
            <h3 class="display display-sm">We'll Respond Within 24 Hours</h3>
          </div>
          <div class="form__grid" style="margin-bottom:1.2rem">
            <div class="form__group">
              <label class="form__label">Your Name *</label>
              <input type="text" class="form__input" placeholder="Full name" id="c-name">
            </div>
            <div class="form__group">
              <label class="form__label">Phone</label>
              <input type="tel" class="form__input" placeholder="+234 800 000 0000" id="c-phone">
            </div>
            <div class="form__group full">
              <label class="form__label">Email Address *</label>
              <input type="email" class="form__input" placeholder="yourname@email.com" id="c-email">
            </div>
            <div class="form__group full">
              <label class="form__label">Subject</label>
              <select class="form__input" id="c-subject" style="background:var(--white);border-color:rgba(0,0,0,0.1);color:var(--charcoal)">
                <option value="" disabled selected>What's this about?</option>
                <option>Enquiry about Birthday package</option>
                <option>Enquiry about Wedding package</option>
                <option>Enquiry about Conference package</option>
                <option>Custom event enquiry</option>
                <option>Pricing questions</option>
                <option>Other</option>
              </select>
            </div>
            <div class="form__group full">
              <label class="form__label">Your Message *</label>
              <textarea class="form__input form__input--textarea" placeholder="Tell us about your event or ask your question…" id="c-msg" style="background:var(--white);border-color:rgba(0,0,0,0.1);color:var(--charcoal)"></textarea>
            </div>
          </div>
          <button class="btn btn-gold form__submit" onclick="submitContact()">
            Send Message
          </button>
          <div id="contactSuccess" style="display:none;margin-top:1rem;padding:1rem;background:rgba(201,168,76,0.1);border:1px solid var(--border);text-align:center;font-size:0.9rem;color:var(--gold)">
            ✦ Message sent! We'll be in touch within 24 hours.
          </div>
        </div>

      </div>
    </div>
  </section>

</div><!-- /page-contact -->

<!-- FOOTER -->
<footer class="footer" id="site-footer">
  <div class="container">
    <div class="footer__grid">
      <div class="footer__brand">
        <a href="#" class="nav__logo" onclick="showPage('home')">Elite<span>Usher</span></a>
        <p>Nigeria's premier event ushering staffing agency. Providing professionally trained ushers for weddings, birthdays, and corporate conferences nationwide.</p>
      </div>
      <div>
        <div class="footer__heading">Services</div>
        <ul class="footer__links">
          <li><a href="#" onclick="showPage('services')">Birthday Ushering</a></li>
          <li><a href="#" onclick="showPage('services')">Wedding Ushering</a></li>
          <li><a href="#" onclick="showPage('services')">Conference Ushering</a></li>
          <li><a href="#" onclick="showPage('pricing')">View Pricing</a></li>
        </ul>
      </div>
      <div>
        <div class="footer__heading">Company</div>
        <ul class="footer__links">
          <li><a href="#" onclick="showPage('home')">About Us</a></li>
          <li><a href="#" onclick="showPage('contact')">Contact</a></li>
          <li><a href="#" onclick="showPage('booking')">Book Now</a></li>
        </ul>
      </div>
      <div>
        <div class="footer__heading">Contact</div>
        <ul class="footer__links">
          <li><a href="tel:+2348000000000">+234 800 000 0000</a></li>
          <li><a href="mailto:hello@eliteusher.com">hello@eliteusher.com</a></li>
          <li><a href="https://wa.me/2348000000000" target="_blank">WhatsApp Us</a></li>
          <li style="color:rgba(255,255,255,0.35);font-size:0.85rem">Lagos, Nigeria</li>
        </ul>
      </div>
    </div>
    <div class="footer__bottom">
      <span>© 2025 EliteUsher Co. All rights reserved.</span>
      <span>Proudly serving Nigeria's finest events.</span>
    </div>
  </div>
</footer>

<!-- ============================================
     JAVASCRIPT
     ============================================ -->
<script>
// ---- PAGE ROUTING ----
function showPage(pageId) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  const page = document.getElementById('page-' + pageId);
  if (page) {
    page.classList.add('active');
    window.scrollTo({ top: 0, behavior: 'smooth' });
    // trigger animations
    setTimeout(initFadeIns, 100);
  }
}

// ---- NAV SCROLL ----
window.addEventListener('scroll', () => {
  const nav = document.getElementById('nav');
  nav.classList.toggle('scrolled', window.scrollY > 50);
});

// ---- MOBILE NAV ----
function openMobile() { document.getElementById('mobileNav').classList.add('open'); document.body.style.overflow = 'hidden'; }
function closeMobile() { document.getElementById('mobileNav').classList.remove('open'); document.body.style.overflow = ''; }

// ---- SCROLL ANIMATIONS ----
function initFadeIns() {
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.1 });

  document.querySelectorAll('.page.active .fade-in, .page.active .stagger-children').forEach(el => {
    observer.observe(el);
  });
}

window.addEventListener('load', initFadeIns);
window.addEventListener('scroll', initFadeIns, { passive: true });

// ---- BOOKING FORM ----
function submitBooking() {
  const name = document.getElementById('b-name').value.trim();
  const phone = document.getElementById('b-phone').value.trim();
  const email = document.getElementById('b-email').value.trim();
  const type = document.getElementById('b-type').value;
  const date = document.getElementById('b-date').value;

  if (!name || !phone || !email || !type || !date) {
    alert('Please fill in all required fields (Name, Phone, Email, Event Type, Date).');
    return;
  }

  // Show success
  document.getElementById('bookingFormContainer').style.display = 'none';
  document.getElementById('bookingSuccess').style.display = 'block';

  // In a real implementation, you'd POST to your backend / email service here
  console.log('Booking submitted:', { name, phone, email, type, date });
}

// ---- CONTACT FORM ----
function submitContact() {
  const name = document.getElementById('c-name').value.trim();
  const email = document.getElementById('c-email').value.trim();
  const msg = document.getElementById('c-msg').value.trim();

  if (!name || !email || !msg) {
    alert('Please fill in Name, Email, and Message.');
    return;
  }

  document.getElementById('contactSuccess').style.display = 'block';
  document.getElementById('c-name').value = '';
  document.getElementById('c-phone').value = '';
  document.getElementById('c-email').value = '';
  document.getElementById('c-msg').value = '';

  console.log('Contact submitted:', { name, email, msg });
}

// ---- SET MIN DATE ----
document.addEventListener('DOMContentLoaded', () => {
  const dateInput = document.getElementById('b-date');
  if (dateInput) {
    const today = new Date().toISOString().split('T')[0];
    dateInput.setAttribute('min', today);
  }
});
</script>

</body>
</html>
