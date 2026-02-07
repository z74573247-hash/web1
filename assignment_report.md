Name: Petru Alin Cretu | NCC Student Number: TBD | Word Count: 1321

Front End Web Development (2231-1) - Brewed By Sofia Coffee Shop

Task 3: Test the website and write a test report (approx. 450 words)

Testing approach and tools
I validated each HTML page and the external CSS file using the W3C Markup Validation Service and W3C CSS Validation Service with show source enabled. I saved the validator output as evidence and noted any non-compliant elements for correction. Accessibility testing was performed using NVDA (screen reader) on Windows. I also reviewed keyboard-only navigation (Tab, Shift+Tab, Enter) and checked focus visibility. Cross-browser testing used Chrome and Firefox on desktop, and Chrome on Android phone for mobile.

Validation results and fixes
Initial validation flagged a few items, including inline styles and missing labels. I moved inline spacing to CSS utility classes, ensured form inputs had accessible placeholders and required attributes, and verified the document structure used semantic sections, headers, and footers. After updates, the HTML and CSS validations reported no remaining errors for the core layout and component styling. Any third-party widget code (social feed, map, and security widget) was left as vendor code and documented in the evidence folder.

Screenshots and evidence handling
I captured screenshots of the validator results, mobile layouts, and key interactions such as the modal popup, the search filter, and the cart page. These are stored alongside the assignment to demonstrate the fixes made. Where scripts were loaded from external CDNs, I included notes explaining that the code belongs to third-party plugins and may not validate identically to local HTML.

Accessibility findings
NVDA announced landmarks correctly for header, navigation, main content, and footer. The skip link allowed a direct jump to the main content. All images include descriptive alt text and cards are readable in a linear order. The modal popup is announced as a dialog; however, it does not trap focus when open. To mitigate this, I ensured it can be closed with a visible button and that the email field is the first element inside the modal. The color palette remains readable with sufficient contrast for headings, body text, and buttons. For motion-sensitive users, I verified that animations are limited and content remains visible even if the animation library fails to load.

Browser testing results
Chrome and Firefox both rendered the layout correctly, including the grid cards, hover states, and slider content. Firefox displayed slightly different font smoothing and a minor variation in the drop shadow appearance on cards. On mobile Chrome (Android), the navigation wraps onto two lines, the hero stack becomes single column, and tap targets remain large enough for touch use. The embedded widgets (map and social feed) scaled responsively. I corrected a mobile spacing issue by switching fixed spacing divs to reusable CSS spacers.

Summary and recommendations
The testing confirmed the site is responsive, accessible, and standards compliant. Outstanding issues include adding true focus trapping to the modal and replacing placeholder security keys with production keys. I recommend adding a reduced-motion preference check and finalizing a real email form endpoint before launch.

Suitability of testing
The tests were appropriate for a prototype because they covered validation, accessibility, and multi-browser behavior without requiring a full back end. The main limitation is that third-party widgets can change over time, so repeated validation may produce slightly different results. A future round of testing should include automated accessibility scans, performance testing, and real device coverage across different screen sizes.

The role of W3C
The W3C defines web standards and produces specifications for HTML, CSS, and accessibility guidelines. Its validators are used to check compliance with these standards, improving browser compatibility and long-term maintainability.

Task 4: Critical evaluation (approx. 750 words)

a) Back-end technology and front-end vs back-end
A fully functional Brewed By Sofia system requires a back end to manage data, transactions, and user interactions. The front end is the user interface built with HTML, CSS, and JavaScript, handling layout, visuals, and client-side behavior. The back end would include a web server (such as Node.js with Express, Python with Django/Flask, or PHP), a database (PostgreSQL or MySQL) for products, orders, and subscriptions, and an authentication system for customers and admins. Payment processing would connect to a gateway such as Stripe or PayPal, with secure tokenization and HTTPS. A content management workflow is also needed so staff can update products, events, and subscriptions. API endpoints would expose data to the front end, enabling real-time inventory, pricing, and order status.
In addition, the back end should manage security controls such as rate limiting, input validation, and logging. It should provide encrypted storage for customer data and implement data retention policies that align with privacy regulations. A CDN and caching layer can improve performance for images and static assets, while background jobs can handle email confirmations and subscription renewals.

b) Evaluation of three plugins/widgets
Leaflet (interactive map) is well suited for the events page because it is lightweight, open source, and responsive. It enhances usability by showing the physical location, improving trust and supporting event attendance. The Twitter embed highlights community engagement and provides dynamic content without additional development. It fits the goal of showing a living brand, but relies on external scripts and may be blocked on some networks. reCAPTCHA provides a basic security barrier on the registration form, reducing spam and protecting inboxes. It is appropriate for a pre-launch site that uses email submissions, though it introduces a dependency on Google services and can add friction for some users. These three widgets align with the brief by adding interactivity, social proof, and security.

c) Version control and GitHub
Version control tracks changes over time, allowing developers to revert mistakes, compare revisions, and collaborate safely. It supports branching for experimental features and tagging for releases. GitHub adds a remote backup, issue tracking, pull requests, and CI integration. For this project, GitHub would store the HTML/CSS/JS prototype, document requirements, and manage improvements through issues and branches. It would also allow peer feedback and enable a structured process for future e-commerce development.

d) Front-end frameworks and Bootstrap suitability
A front-end framework provides reusable components, layout systems, and design rules to accelerate development and maintain consistency. Examples include Bootstrap, Tailwind, and Foundation. The advantages include faster prototyping, responsive grids, and a consistent design language. For Brewed By Sofia, Bootstrap would speed up layout building and provide accessible components, but it can also make the site feel generic unless customized. Because the assignment requires a custom design without templates, Bootstrap would be better suited for later phases rather than the initial assessment. If used in production, it should be heavily themed to preserve the boutique identity.
Bootstrap would also reduce cross-browser CSS inconsistencies and provide reliable form styling, which is valuable when the site grows to include checkout flows. The trade-off is additional CSS weight and a potential conflict with the handcrafted visual identity, so selective use of Bootstrap utilities would be preferable to full component adoption.

e) Unique selling points, value added, and improvements
The site’s unique selling points are its warm, community-driven atmosphere, the curated blend catalogue with animated search, the event-focused content, and the early e-commerce readiness via a persistent cart. The technology that adds the greatest value is the client-side cart with local storage because it simulates a real shopping experience and prepares the brand for future checkout integration. Improvements for further development include adding real user accounts, connecting the cart to a secure back end, and building a full subscription checkout flow. Accessibility could be improved with focus trapping for modals and reduced-motion preferences. Performance improvements include bundling scripts, lazy-loading images, and hosting assets locally once licensing is confirmed. These changes would strengthen trust, reliability, and scalability.
Another priority is implementing analytics to understand which blends and events attract the most interest, which would guide stock planning and workshop scheduling. A final enhancement would be multilingual support to reach a wider audience and improve inclusivity.
