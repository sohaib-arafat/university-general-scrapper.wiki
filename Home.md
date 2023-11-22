# Palestinian Universities Scrappers Collection

## Overview

Welcome to the Palestinian Universities Scrappers CollectionScrapers Collection! This set of scrapers has been created to facilitate the development of [Masaaq.net](https://masaaq.net/#/), a platform designed to assist university students in sharing educational materials. The scrapers focus on gathering essential data about universities, specifically their majors, by extracting information from study plans available in English.

## Purpose

The primary goal of these scrapers is to streamline the process of populating the Masaaq database with accurate and up-to-date information on university majors. By providing the link to the study plan in English, the scrapers automatically retrieve, validate, and add the relevant data to the database. The manual intervention required is minimal, limited to changing the faculty or school in the code.

## Getting Started

To us this scrapers collection, follow these steps:

1. **Clone the Repository:**

   ```bash
   git clone https://github.com/arafat2nd/university-general-scrapper.git

2. **Navigate to the Project Directory:**
   ```bash
   cd university-general-scrapper

3. **Open the Scrapers File:**
   Open the scraper file corresponding to the university you want to scarp.

4. **Adjust Faculty/School:**
   Locate the section for changing the faculty/school and make the necessary adjustments.

5. **Run the Scraper:**
   ```bash
    node filename.js

6. **Provide The Major/Program Link**
   The scrapper will prompt to enter the link (The page language should be in English ,the scrapper will navigate to the Arabic page automatically.

7.**Validate The Data**
  After the scrapper is done it will prompt to ask if it should add the data to the database or not.

## Supported Universities

1. **An-Najah National University**
2. **Birzeit University**
3. **Arab American University - Jenin**
4. **Palestine Technical University – Kadoorie**
5. **Bethlehem University**
6. **Palestine Polytechnic University**
7. **Hebron University**

## Dependencies
1. **Puppeteer**
2. **Firebase Admin SDK**

## License
**This project is licensed under the [MIT License](https://opensource.org/license/mit/).**