# Usha Cart

A responsive e-commerce storefront built as a Maven WAR project, retaining the Java 17 / Jakarta Servlet 6 / Tomcat 10+ project setup from the supplied Aditya University portal.

## Features
- Responsive storefront and category navigation
- Product catalogue with search, category filters and sorting
- Add-to-cart, quantity updates and remove actions
- Cart drawer with subtotal and delivery estimate
- Checkout form with client-side validation
- Cart persistence using browser localStorage

## Run locally
You can open `src/main/webapp/index.html` directly in a browser, or deploy the WAR to Apache Tomcat 10+.

To build the WAR (requires Maven and JDK 17):

```bash
mvn clean package
```

The deployable file will be `target/usha-cart.war`.

## Important demo limitation
This version is a front-end prototype. Cart data is stored in the visitor's browser. Checkout displays a demo confirmation only; it does not create server-side orders, connect to a database, authenticate users, or process real payments. Before production use, add a backend order API, database, server-side validation, authentication, HTTPS, and a trusted payment gateway.
