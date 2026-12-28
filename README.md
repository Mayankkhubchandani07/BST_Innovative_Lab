[README-BST-Innovation-Lab.md](https://github.com/user-attachments/files/36925463/README-BST-Innovation-Lab.md)
# BST Innovation Lab Website

A beginner-friendly front-end website inspired by the BST Innovation Lab
design. It is built using only **HTML, CSS, and JavaScript**---no
frameworks or build tools are required.

## Project Overview

The website introduces the Innovation Lab, highlights its activities and
featured projects, explains how students can join, and answers common
questions.

## Features

-   Responsive navigation bar with a mobile menu
-   Hero section with calls to action
-   Innovation Lab activity cards
-   Animated statistics when the statistics section enters the screen
-   Featured project cards
-   Three-step "How to join" section
-   Clubs overview table
-   Interactive FAQ accordion (answers are closed by default; one answer
    opens at a time)
-   Footer navigation
-   Smooth scrolling and responsive layouts for smaller screens

## Technologies Used

-   **HTML5** -- page structure and content
-   **CSS3** -- layout, colours, responsive design, hover effects, and
    cube illustrations
-   **JavaScript** -- mobile menu, FAQ accordion, and animated counters

No React, Bootstrap, Tailwind, or other framework is used.

## Project Structure

``` text
BST-Innovation-Lab/
├── index.html
├── style.css
├── script.js
└── README.md
```

Keep `index.html`, `style.css`, and `script.js` in the same folder. The
HTML file links to the CSS and JavaScript files by these names.

## How to Run the Website

1.  Download or extract the project folder.
2.  Open the folder in Visual Studio Code.
3.  Make sure all three project files are in the same folder.
4.  Open `index.html` in a browser.

**Optional:** If you have the VS Code Live Server extension, right-click
`index.html` and select **Open with Live Server**. The browser will
refresh when you save changes.

You do not need to install packages or run a build command.

## Website Sections

  -----------------------------------------------------------------------
  Section                             Description
  ----------------------------------- -----------------------------------
  Home                                Main introduction and navigation

  What happens in the lab             Hackathons, robotics, and
                                      open-source activities

  Statistics                          Animated summary numbers

  Featured builds                     Example student project cards

  How to join                         Three steps for joining the lab

  Clubs at a glance                   Overview of the four clubs

  Common questions                    Expandable FAQ answers

  Footer                              Quick links and institute name
  -----------------------------------------------------------------------

## JavaScript Functionality

### 1. Mobile navigation

The menu button adds or removes the `show` class on the navigation
links. Selecting a navigation link closes the menu.

### 2. FAQ accordion

When a question is clicked, JavaScript closes the other FAQ items and
opens the selected answer. Clicking the same open question closes it.

### 3. Animated statistics

The counters read their target values from each element's `data-target`
attribute. When the statistics section enters the visible screen area,
the numbers count up to those values.

## Customisation

-   **Change text:** Edit the relevant content in `index.html`.
-   **Change colours, spacing, or fonts:** Edit the styles in
    `style.css`.
-   **Change FAQ answers:** Update the text inside the `.faq-answer`
    elements in `index.html`.
-   **Change counter values:** Update the `data-target` values on the
    `.count` elements in `index.html`.
-   **Change navigation destinations:** Update the section IDs and
    matching `href` values.

## Notes

-   The featured builds and statistics are sample content used for the
    website design. Update them if you have verified information from
    the college.
-   The Join and Contact links currently navigate to sections on this
    page. Connect them to an official form or contact address only when
    you have the correct details.
-   This is a front-end website. It does not include a database, login
    system, or backend form submission.

## Credits

Created as a student front-end website project using HTML, CSS, and
JavaScript.
