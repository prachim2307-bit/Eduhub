# PROJECT DOCUMENTATION
# EduLearn – Online Learning Platform

## 1. Introduction

EduLearn is a modern, responsive educational website designed to provide students with an easy and accessible online learning experience.

The website allows students to explore different courses, learn about educational opportunities, read student reviews and contact the platform for further information.

The main aim of EduLearn is to make online education more accessible, engaging and convenient for students.

The website is developed using HTML, CSS and Bootstrap 5 without using JavaScript, React or other programming frameworks.

## 2. Objectives of the Project

The main objectives of developing EduLearn are:

1. To create a user-friendly educational website.
2. To provide information about different online courses.
3. To make educational resources easily accessible.
4. To create an attractive and responsive user interface.
5. To provide information about the platform and its services.
6. To allow students to share feedback through reviews.
7. To provide a contact form for communication.

## 3. Technologies Used

The following technologies are used in the development of this website:

### 3.1 HTML5

HTML stands for HyperText Markup Language.

It is used to create the basic structure of the website.

HTML is responsible for:
- Creating headings and paragraphs.
- Adding images.
- Creating navigation menus.
- Adding buttons and links.
- Creating forms.
- Dividing the website into different sections.

### 3.2 CSS3

CSS stands for Cascading Style Sheets.

It is used to design and improve the appearance of the website.

CSS is responsible for:
- Background colours.
- Font styles and sizes.
- Spacing and alignment.
- Hover effects.
- Card designs.
- Responsive styling.
- Overall website appearance.

### 3.3 Bootstrap 5

Bootstrap is a frontend CSS framework used to create responsive and mobile-friendly websites.

It provides predefined classes and components that simplify website development.

Bootstrap is used for:
- Responsive navigation bar.
- Grid system.
- Course cards.
- Buttons.
- Contact forms.
- Layout and spacing.
- Responsive columns.

Official documentation: https://getbootstrap.com/docs/5.3/

## 4. Project Structure

The project contains two main files:

**EduLearn/**

- index.html
- style.css

### index.html

This file contains the complete HTML structure of the website, including:
- Navigation bar.
- Hero section.
- Courses section.
- About section.
- Reviews section.
- Contact section.
- Footer.

### style.css

This file contains the custom CSS used to design the website.

It controls:
- Colours and typography.
- Section backgrounds.
- Card shadows.
- Hover animations.
- Image sizing.
- Responsive adjustments.

## 5. Website Sections and Their Functionality

### 5.1 Navigation Bar

The navigation bar appears at the top of the website.

It contains:
- EduLearn logo.
- Home.
- Courses.
- About.
- Reviews.
- Contact.
- Get Started button.

**Purpose:**

It allows visitors to navigate between different sections of the website easily.

**Technologies Used:** HTML, CSS and Bootstrap Navbar classes.

### 5.2 Hero Section

The hero section is the first major section visible when a visitor opens the website.

It contains:
- Main heading: "Unlock Your Potential With Online Learning".
- Short description of the platform.
- Explore Courses button.
- Learn More button.
- Student learning image.

**Purpose:**

It introduces the website and encourages visitors to explore available courses.

### 5.3 Popular Courses Section

This section displays four popular courses:

1. Web Development
2. Python Programming
3. Artificial Intelligence
4. Data Science

Each course is displayed using a Bootstrap card.

Every card contains:
- Course image.
- Course title.
- Short description.
- Enroll Now button.

**Purpose:**

It helps students explore different learning opportunities.

**Technologies Used:** Bootstrap Cards and Grid System.

### 5.4 About Us Section

This section introduces the EduLearn platform.

It explains the importance of accessible education and highlights the benefits of using the platform.

It also displays statistics:

- 50+ Online Courses.
- 10K+ Happy Students.
- 30+ Expert Teachers.
- 100% Learning Support.

**Purpose:**

To build trust and provide visitors with information about the educational platform.

### 5.5 Student Reviews Section

This section displays feedback from three students.

Each review contains:
- Five-star rating.
- Student feedback.
- Student name.

**Purpose:**

To demonstrate student satisfaction and improve the credibility of the platform.

### 5.6 Contact Section

The contact section contains a simple form with three fields:

1. Name.
2. Email.
3. Message.

It also contains a Send Message button.

**Purpose:**

To provide visitors with a way to communicate with the educational platform.

Note: The form is currently a frontend design. It does not store or send messages because no backend or form-processing service has been implemented.

### 5.7 Footer Section

The footer is displayed at the bottom of the website.

It contains:
- Website name.
- Tagline: "Learn Today. Lead Tomorrow."
- Copyright information.

**Purpose:**

To provide basic website information and complete the overall design.

## 6. Design and User Interface

The website uses a modern and minimal design.

### Colour Scheme

The main colours used are:

- Navy Blue: Used for headings and footer.
- Purple: Used for buttons and highlights.
- White: Used for backgrounds and cards.
- Light Purple: Used for section backgrounds.

### Typography

Arial is used as the primary font because it is simple and easy to read.

### Visual Elements

The website uses:
- Rounded corners.
- Image-based course cards.
- Soft shadows.
- Hover animations.
- Consistent spacing.
- Clear navigation.

## 7. Responsive Design

The website is designed to adjust to different screen sizes.

Bootstrap's grid system is used to create responsive layouts.

The following classes are used:

- `container`: Provides a responsive content area.
- `row`: Creates horizontal rows.
- `col-lg-6`: Creates two columns on large screens.
- `col-md-6`: Creates two columns on medium screens.
- `col-lg-3`: Creates four columns on large screens.
- `g-4`: Adds spacing between columns.

A CSS media query is also used to adjust the hero heading and layout on smaller screens.

This helps improve the viewing experience on desktops, tablets and mobile devices.

## 8. Navigation and Links

The website uses HTML anchor links for navigation.

Examples:

- `href="#home"` navigates to the Home section.
- `href="#courses"` navigates to the Courses section.
- `href="#about"` navigates to the About section.
- `href="#reviews"` navigates to the Reviews section.
- `href="#contact"` navigates to the Contact section.

CSS smooth scrolling is enabled using:

`scroll-behavior: smooth;`

This makes navigation between sections smoother.

## 9. Key Features

The major features of EduLearn are:

1. Modern and attractive user interface.
2. Responsive website layout.
3. Simple navigation system.
4. Multiple course categories.
5. Student testimonial section.
6. Contact form design.
7. Interactive hover effects.
8. Bootstrap-based components.
9. Easy-to-understand website structure.
10. Lightweight frontend implementation.

## 10. Installation and Execution

The following steps are required to run the project:

**Step 1:** Install Visual Studio Code.

**Step 2:** Create a folder named EduLearn.

**Step 3:** Create two files:
- index.html
- style.css

**Step 4:** Copy the respective HTML and CSS code into the files.

**Step 5:** Save both files.

**Step 6:** Open index.html in a web browser.

**Step 7:** Make sure you have an active internet connection because Bootstrap CSS and website images are loaded through external links.

## 11. Testing

The website can be tested using the following methods:

| Test Case | Expected Result |
|---|---|
| Open website | Homepage should load |
| Click Home | Home section should appear |
| Click Courses | Courses section should appear |
| Click About | About section should appear |
| Click Reviews | Reviews section should appear |
| Click Contact | Contact section should appear |
| Click Explore Courses | Courses section should open |
| Click Enroll Now | Contact section should open |
| Resize browser | Layout should adjust |
| Hover over course cards | Hover effect should appear |

## 12. Limitations

Although EduLearn provides a complete frontend design, it has certain limitations:

1. No user registration or login system.
2. No database connectivity.
3. No actual online course enrollment.
4. No payment gateway.
5. Contact form does not send messages.
6. Course information is currently static.
7. Student reviews are sample content.
8. No student dashboard or learning progress tracking.

Additionally, the mobile navbar toggle button requires Bootstrap JavaScript to function. The current implementation intentionally uses CSS without including JavaScript.

## 13. Future Scope

The website can be improved further by adding the following features:

1. Student registration and login.
2. Online course enrollment.
3. Video lecture integration.
4. Online examinations and quizzes.
5. Student dashboard.
6. Course progress tracking.
7. Payment gateway integration.
8. Database connectivity.
9. Admin panel for managing courses.
10. Certificate generation after course completion.

These improvements can transform EduLearn into a complete online learning management system.

## 14. Conclusion

EduLearn is a responsive educational website developed using HTML5, CSS3 and Bootstrap 5.

The project demonstrates the practical implementation of frontend web development concepts, including HTML structure, CSS styling, Bootstrap components, responsive layouts and website navigation.

The website provides an attractive interface where students can explore courses, learn about the platform and contact the educational service.

This project helped demonstrate the importance of designing user-friendly and responsive websites using modern frontend technologies.

**Project Name:** EduLearn – Online Learning Platform

**Technologies:** HTML5, CSS3 and Bootstrap 5

**Project Type:** Frontend Web Development

**Developed For:** Educational Purpose
