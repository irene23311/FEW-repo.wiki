
I evaluated my midterm project using the WAVE accessibility tool. The results showed a strong baseline of accessibility:
WAVE found no accessibility errors, meaning the site followed WCAG structure and labeling rules. All required elements—including headings, alt text, forms, and semantic markup—were correctly used.
All text/background color pairings met WCAG AA contrast guidelines, ensuring readability for users with low vision.
There were no structural or navigational warnings such as skipped headings or unclear links.
The <html lang> attribute was correctly set, improving screen reader pronunciation.
The report listed 29 ARIA uses (labels, tabindex, etc.). These were informational, not errors. I reviewed them to ensure they:
Did not conflict with native HTML semantics
Were necessary for navigation
What I need to do next:Added missing alt text to icons, Improved heading hierarchy (H2/H3), Added descriptive button labels, Ensured all interactive elements were keyboard focusable, Removed unnecessary ARIA attributes