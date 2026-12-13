# Hotels XML Schema

A small XML project that models Arizona hotel data and validates it against an XML Schema. It was built for ASU's CSE 445 course in Fall 2025 to practice XML design, schema validation, and using GitHub Pages as a static file hosting service.

Live page: https://pokanoise.github.io/Hotels-XML-Schema/

## What is in here

- `Hotels.xml`
  - Data for 11 Arizona hotels in Tempe, Gilbert, Chandler, and Mesa
  - Each hotel has a name, one or more phone numbers, and a full address
  - Each address carries a required nearest airport attribute
  - Most hotels also carry an optional rating attribute
- `Hotels.xsd`
  - The XML Schema that defines the structure above
  - Name and address appear exactly once per hotel
  - Phone can repeat, because some hotels list more than one number
  - Rating is optional, nearest airport is required
- `HotelsErrors.xml`
  - The same data with five deliberate errors planted in it
  - Each error is labeled with a comment
  - It exists to prove the schema catches bad data, for example a missing phone element or a duplicated name element
- `index.html`
  - A small page with a toggle between the styled view and the raw XML
  - Hosted with GitHub Pages
- `styles.css`
  - Stylesheet linked from `Hotels.xml`
  - Renders the raw XML as a readable page of hotel cards in the browser

## What I learned

Designing the schema first forced clear decisions about the data. For example, phone numbers repeat, so the schema allows one or more, while a hotel has exactly one name and one address. The errors file was the other half of the lesson. A schema is only useful if it actually rejects broken data, so I tested it against data that was broken on purpose.

## Tech

XML · XSD · HTML · CSS · GitHub Pages
