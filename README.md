# George is a motherfucker!!!!

# Coffee Junkie

Coffee Junkie is a beginner-friendly, static website for a fictional coffee shop based in Thessaloniki, Greece. The project presents the coffee shop through multiple HTML pages and demonstrates basic web development concepts including page structure, navigation, tables, forms, local images, and shared CSS styling.

## Overview

This project was built as a learning exercise to practice HTML and CSS. It contains separate pages for the homepage, company information, contact details, and products, with navigation and a common visual style shared across the website.

## Main Features

- Multi-page website structure
- Shared navigation links across the main pages
- Homepage with a welcome message and coffee image
- About page describing the fictional coffee shop and its location
- Product page displaying Espresso, Cappuccino, Latte, Mocha, and Tea in an HTML table
- Contact page layout with fields for name, email, and message
- Standalone footer page with address, phone, email, and copyright information
- Shared CSS stylesheet for headings, text, links, tables, forms, and footer elements
- Email actions using `mailto:` and Gmail compose

## Technologies Used

- HTML5
- CSS3
- Local JPG image assets
- Git
- GitHub

There is no JavaScript, framework, backend, or database in the current implementation.

## Project Structure

```text
Project-Coffee-Station/
├── assets/
│   └── coffee1.jpg
├── css_files/
│   └── style.css
├── about_us.html
├── contact.html
├── footer.html
├── index.html
├── menu.html
├── products.html
└── README.md
```

### File and Folder Descriptions

| Path | Description |
|---|---|
| `index.html` | Main homepage |
| `about_us.html` | Coffee shop information and fictional address |
| `contact.html` | Contact information form layout |
| `products.html` | Product table with descriptions and prices |
| `menu.html` | Navigation and welcome page |
| `footer.html` | Standalone footer content |
| `css_files/style.css` | Shared site-wide styles |
| `assets/coffee1.jpg` | Coffee image used throughout the pages |

## Installation

No package installation or build step is required.

### Option 1: Open Directly

1. Clone or download the repository.
2. Open the project folder.
3. Open `index.html` in a web browser.

```bash
git clone https://github.com/charalampostsamaslidis-cell/Project-Coffee-Station.git
cd Project-Coffee-Station
```

### Option 2: Run with a Local Server

Using a local server is recommended for development.

#### Visual Studio Code

1. Install the **Live Server** extension.
2. Open `index.html`.
3. Select **Open with Live Server**.

#### Python

Run this command in the project directory:

```bash
python -m http.server 8000
```

Visit `http://localhost:8000` in a browser.

## Usage

- Use the navigation links to move between the pages.
- Open `products.html` to view the product table.
- Open `about_us.html` to read about the coffee shop.
- Open `contact.html` to view the contact form fields.
- Open `footer.html` to view its standalone footer content.

The contact form is currently a visual layout only. It does not send or store submitted information.

## Current Scope

The displayed products, prices, address, phone number, and email addresses are demonstration content. The website does not currently include:

- JavaScript interactions
- Form submission or validation
- A database
- User accounts
- Shopping cart or checkout functionality
- Online payments

## Author

Created by [charalampostsamaslidis-cell](https://github.com/charalampostsamaslidis-cell) as a beginner HTML and CSS portfolio project.
