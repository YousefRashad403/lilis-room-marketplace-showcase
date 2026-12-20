# Lili's Room Bazaar

A multi-vendor marketplace for an Egyptian bazaar: a storefront where shoppers browse independent sellers and their products, a cart and checkout with InstaPay and PayPal, and an admin dashboard that runs the catalogue, the orders, the sellers and the promotions.

**The code is private.** This repository is the showcase: screenshots of every page and a walkthrough of how the site works. The source lives in a private repository. For access or questions, reach me on [LinkedIn](https://www.linkedin.com/in/yousefrashad06/).

Server-rendered PHP on MySQL, no framework, with a seller side and an admin side behind logins.

## Storefront

The home page: hero slider, a welcome block, featured products pulled from the catalogue, a seller strip and customer reviews.

![Home page](screenshots/01-home.jpg)

All products grouped by category, and a single category with its filter rail (sub-category, price range, seller, colour, sale items).

![Shop](screenshots/02-shop.jpg)

![Category](screenshots/03-category.jpg)

A product page: gallery, colour and size selection, stock state, add to cart and wishlist, and the description, specification and warranty tabs.

![Product](screenshots/04-product.jpg)

The seller directory and a single seller's storefront.

![Sellers](screenshots/05-sellers.jpg)

![Seller](screenshots/06-seller.jpg)

About, contact, policies, and the application form for a new seller.

![About](screenshots/07-about.jpg)

![Contact](screenshots/08-contact.jpg)

![Policies](screenshots/09-policies.jpg)

![Sell with us](screenshots/12-sell-with-us.jpg)

Customer sign-in and sign-up.

![Login](screenshots/10-login.jpg)

![Sign up](screenshots/11-signup.jpg)

## Shopping and checkout

The cart, with quantity controls, per-item removal and an order summary.

![Cart](screenshots/13-cart.jpg)

Wishlists, then the checkout, with shipping details, promo code, cashback points and the payment choice, in both currencies below.

![Wishlist](screenshots/14-wishlist.jpg)

## One shop, two currencies

Every other screenshot here is the site as an Egyptian visitor sees it. The site reads the visitor's country once per session, and every page prices from that one rule. An Egyptian visitor gets EGP and InstaPay, Paymob or cash on delivery. A visitor anywhere else gets USD and PayPal or a card. Same cart, same page, two visitors.

![Checkout as a visitor in Egypt](screenshots/35-checkout-egp.jpg)

Checkout as a visitor in Egypt: prices in EGP, with InstaPay, Paymob and cash on delivery.

![Checkout as a visitor outside Egypt](screenshots/34-checkout-usd.jpg)

Checkout as a visitor outside Egypt: the same cart in USD, with PayPal or card.

The cart carries the same rule: the summary is the sum of the line items, in the visitor's currency.

![Cart as a visitor outside Egypt](screenshots/36-cart-usd.jpg)

The InstaPay page, where the customer transfers and uploads the receipt, and the PayPal handoff.

![InstaPay](screenshots/16-instapay.jpg)

Order history and a single order with its items, shipping address, payment state and a status timeline.

![Orders](screenshots/17-orders.jpg)

![Order details](screenshots/18-order-details.jpg)

The customer profile.

![Profile](screenshots/19-profile.jpg)

## Seller dashboard

A seller signs in to their own side: their products, their orders and their profile.

![Seller products](screenshots/31-seller-products.jpg)

![Seller orders](screenshots/32-seller-orders.jpg)

![Seller profile](screenshots/33-seller-profile.jpg)

## Admin dashboard

The dashboard runs the whole marketplace. Products, with filters, featured and on-offer flags, and delete:

![Products](screenshots/20-dash-products.jpg)

Orders, with status and payment filters and a PDF export:

![Orders](screenshots/21-dash-orders.jpg)

Users, reviews, and categories with sub-categories:

![Users](screenshots/22-dash-users.jpg)

![Reviews](screenshots/23-dash-reviews.jpg)

![Categories](screenshots/24-dash-categories.jpg)

Promo codes, shipping costs per governorate, and the cashback settings:

![Promo codes](screenshots/25-dash-promos.jpg)

![Shipping costs](screenshots/26-dash-shipping.jpg)

![Cashback](screenshots/27-dash-cashback.jpg)

The homepage slider, the sellers, and seller applications waiting for review:

![Sliders](screenshots/28-dash-sliders.jpg)

![Sellers](screenshots/29-dash-sellers.jpg)

![Applications](screenshots/30-dash-applications.jpg)

## How it works

- **Two logins, three roles.** Customers sign in through `login.php`, sellers and admins through the same form, which returns the role and routes each one to their own side. Each role gets its own PHP session.
- **Multi-vendor from the ground up.** Products carry a seller, order items carry the seller they came from, and the seller dashboard only ever shows a seller their own rows.
- **Two currencies, two sets of payment options.** The visitor's country decides the currency and what they can pay with: InstaPay, Paymob and cash on delivery inside Egypt, PayPal or card outside it. InstaPay takes a transfer with a receipt upload for review; PayPal runs with success, failure and cancel callbacks that update the order.
- **Bilingual data, English interface.** Categories, products and governorates carry Arabic names alongside the English ones.
- **PDF export.** An order, or the whole order list, exports to PDF from the dashboard.

## The demo data

The screenshots come from a local copy loaded with the bazaar's real catalogue: products, prices, categories, sliders and seller brands. Everything with a person behind it is invented for the demo, including the customers, their orders, the reviews and the contact details on the pages.
