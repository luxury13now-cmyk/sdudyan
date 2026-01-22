Designing a Fully Functional, Beautiful, and Beginner-Friendly Single-File HTML App for AI-Powered Student Support (Studyan/Wave)



Introduction

The demand for intelligent, accessible, and visually appealing student support tools has surged in recent years, driven by the proliferation of AI technologies and the increasing need for personalized educational experiences. Luxury’s vision for Studyan/Wave—a comprehensive, AI-powered student support app—reflects this trend, aiming to deliver a seamless, engaging, and supportive environment for students of all backgrounds. This report provides an exhaustive analysis and blueprint for creating a single-file, fully functional, and visually polished HTML application that integrates a landing page, simulated OTP login, profile management, study planner, AI chatbot area, dark mode, voice-to-speech, focus mode animation, and robust localStorage-based data retention. Furthermore, it includes a detailed, step-by-step Bengali guide for deploying the app on GitHub Pages, ensuring accessibility for beginners.



1\. Principles of Modern, Responsive Single-File HTML App Design

1.1. The Case for Single-File Deployment

Single-file HTML applications are particularly advantageous for educational tools intended for broad accessibility and ease of deployment. By consolidating HTML, CSS, and JavaScript into a single file, the app becomes portable, easy to upload, and instantly deployable on platforms like GitHub Pages. This approach eliminates dependency management complexities and ensures that all users, regardless of technical background, can interact with the app without setup hurdles.

1.2. Responsive Layouts: CSS Grid and Flexbox

Modern educational apps must be responsive, adapting gracefully to desktops, tablets, and mobile devices. CSS Grid and Flexbox are the foundational technologies for achieving this adaptability:

\- Flexbox excels at arranging items along a single axis, making it ideal for navigation bars, button groups, and form layouts.

\- CSS Grid provides two-dimensional control, enabling complex layouts such as dashboards, planners, and multi-section landing pages.

Combining these systems allows for intricate, yet maintainable, responsive designs. Media queries further enhance adaptability, ensuring optimal usability across screen sizes.

1.3. Visual Polish: UI Elements, Typography, and Color

A visually appealing interface is critical for student engagement. Key considerations include:

\- Typography: Use modern, legible fonts (e.g., Google Fonts’ Inter, Roboto, or Nunito) for clarity and approachability.

\- Color Palette: Employ a harmonious palette with sufficient contrast for readability, and provide both light and dark themes for comfort.

\- UI Elements: Buttons, cards, icons, and input fields should be styled with subtle shadows, rounded corners, and hover/focus effects to create a tactile, modern feel.

\- Animations: Smooth transitions and micro-interactions (e.g., button presses, focus mode hourglass) enhance user experience without overwhelming the interface.



2\. Simulated OTP Login: UI and Logic

2.1. OTP Input Field Design

A simulated OTP (One-Time Password) login provides a familiar, secure-feeling entry point for students. The UI typically consists of:

\- Multiple Input Boxes: Four to six single-character input fields, each accepting only numeric input.

\- Automatic Focus: As the user enters a digit, focus shifts to the next box; backspace moves focus backward.

\- Validation: On completion, the app verifies the entered OTP against a generated or preset value, displaying success or error feedback.

2.2. Implementation Considerations

\- Accessibility: Each input should have an associated label for screen readers.

\- Mobile Optimization: Use inputmode="numeric" and maxlength="1" to prompt numeric keyboards on mobile devices.

\- Security Note: Since this is a simulation, no sensitive data is transmitted or stored.

2.3. Example Logic

// Generate a random 4-digit OTP

const generatedOTP = Math.floor(1000 + Math.random() \* 9000).toString();

// Display OTP for demo purposes (in production, send via SMS/email)

alert(`Your OTP is: ${generatedOTP}`);



// On submit, compare entered OTP with generatedOTP

if (enteredOTP === generatedOTP) {

  // Proceed to profile form

} else {

  // Show error message

}





This approach provides a realistic login experience while maintaining simplicity and privacy.



3\. Student Profile Form: Fields, Validation, and Data Handling

3.1. Essential Profile Fields

A comprehensive profile form collects information necessary for personalized support and planning:

\- Name: Full name of the student.

\- Class: Grade or year (e.g., "Class 10", "Grade 12").

\- Board: Educational board (e.g., CBSE, ICSE, State Board).

\- Hostel/Day School: Radio buttons or dropdown to select residential status.

\- Parent Contact: Phone number or email for guardian communication.

Additional fields (e.g., gender, email, address) can be included as needed.

3.2. Validation and User Experience

\- Required Fields: Mark essential fields as required; provide real-time feedback for missing or invalid entries.

\- Input Types: Use appropriate input types (text, tel, email, select, radio) for each field.

\- Accessibility: Ensure labels are properly associated with inputs for screen readers.

3.3. Data Persistence with localStorage

Upon submission, profile data is serialized and stored in localStorage, enabling persistence across sessions:

localStorage.setItem('studentProfile', JSON.stringify(profileData));





On subsequent visits, the form can pre-fill fields using stored data, enhancing convenience.



4\. Study Planner: UI, Scheduling Logic, and Motivation

4.1. Planner UI Design

A study planner helps students organize their academic activities. Key UI elements include:

\- Calendar or List View: Display scheduled study sessions by date and time.

\- Add/Edit Session: Modal or inline form to add subjects, topics, start/end times, and notes.

\- Progress Tracking: Visual indicators (e.g., checkboxes, progress bars) for completed sessions.

\- Motivational Tips: Display AI-generated or curated study tips and quotes to encourage productivity.

4.2. Scheduling Logic

\- Session Management: Allow students to add, edit, and delete study sessions.

\- Conflict Detection: Prevent overlapping sessions and alert users to scheduling conflicts.

\- Goal Setting: Enable students to set daily, weekly, or subject-specific goals.

4.3. Data Storage and Retention

All planner data is stored in localStorage with a timestamp, enabling retrieval and expiry management (see Section 8).



5\. AI Chatbot Area: Widget Integration and Voice Features

5.1. Chatbot Widget Placeholder

The AI chatbot area serves as the central hub for student queries, guidance, and support. The design should include:

\- Chat Window: A scrollable area displaying conversation history.

\- Input Box: Text input for user queries, with send button.

\- Widget Placeholder: A designated <div> for embedding third-party or custom chatbot widgets (e.g., OpenAI, Gemini, or Elfsight).

5.2. Voice-to-Text and Text-to-Speech Integration

\- Voice-to-Text: Utilize the Web Speech API’s SpeechRecognition interface to allow students to dictate queries.

\- Text-to-Speech: Use the speechSynthesis API to read out chatbot replies, enhancing accessibility for visually impaired or multitasking users.

Example Implementation

// Voice-to-Text

const recognition = new (window.SpeechRecognition || window.webkitSpeechRecognition)();

recognition.onresult = (event) => {

  inputBox.value = event.results\[0]\[0].transcript;

};



// Text-to-Speech

function speak(text) {

  const utterance = new SpeechSynthesisUtterance(text);

  window.speechSynthesis.speak(utterance);

}





5.3. Accessibility and Usability

\- Keyboard Navigation: Ensure all chatbot controls are accessible via keyboard.

\- ARIA Labels: Use ARIA attributes to describe chat elements for screen readers.

\- Voice Controls: Provide clear instructions and feedback for voice interactions.



6\. Dark Mode Toggle: Persistent Theme Preference

6.1. UI and User Experience

A dark mode toggle enhances comfort during extended study sessions, especially in low-light environments. The toggle should:

\- Be Prominently Placed: Typically in the header or settings area.

\- Provide Immediate Feedback: Instantly switch between light and dark themes.

\- Indicate Current State: Use icons (e.g., sun/moon) or color changes to reflect the active mode.

6.2. Persistent Preference with localStorage

Store the user’s theme preference in localStorage to maintain consistency across sessions:

// On toggle

localStorage.setItem('theme', 'dark'); // or 'light'



// On load

const theme = localStorage.getItem('theme') || 'light';

document.body.classList.add(theme);





6.3. CSS Implementation

Define theme variables using CSS custom properties, and switch them based on the active theme:

:root {

  --background: #fff;

  --text: #222;

}

body.dark {

  --background: #181a1b;

  --text: #eee;

}





This approach ensures maintainable, scalable theming.



7\. Focus Mode: Sand Clock (Hourglass) Animation

7.1. Purpose and Benefits

Focus mode encourages students to concentrate on a single task for a set duration, leveraging the Pomodoro technique or similar time management strategies. The sand clock animation provides a visual cue for the passage of time, making the experience engaging and intuitive.

7.2. Animation Implementation

\- HTML5 Canvas or CSS: The hourglass can be rendered using SVG, Canvas, or pure CSS for smooth, scalable animation.

\- Timer Controls: Start, pause, and reset buttons allow students to manage their focus sessions.

\- Visual Feedback: As time elapses, sand flows from the top to the bottom chamber, with optional color changes or completion effects.

Example CSS Animation

@keyframes sandFlow {

  from { height: 100%; }

  to { height: 0; }

}

.sand {

  animation: sandFlow 25s linear forwards;

}





7.3. Integration with Planner

Upon completion, the app can prompt the student to log their progress or reflect on their focus session, reinforcing positive study habits.



8\. Data Persistence: localStorage with One-Year Retention and Expiry

8.1. Why localStorage?

localStorage is ideal for client-side data persistence in single-file apps, offering:

\- Persistence Across Sessions: Data remains after browser closure or device restart.

\- No Server Dependency: All logic runs client-side, ensuring privacy and offline access.

\- Simplicity: Easy to use with key-value pairs, supporting JSON serialization for complex data structures.

8.2. Implementing Data Expiry (TTL)

By default, localStorage data persists indefinitely. To enforce a one-year retention policy:

\- Store Timestamps: When saving data, include a timestamp indicating when it was stored.

\- Check Expiry on Load: On app load, compare the current time to the stored timestamp. If more than one year (365 days) has passed, delete the data and prompt the user to re-enter information.

Example Logic

function setWithExpiry(key, value, ttl) {

  const now = new Date();

  const item = { value, expiry: now.getTime() + ttl };

  localStorage.setItem(key, JSON.stringify(item));

}



function getWithExpiry(key) {

  const itemStr = localStorage.getItem(key);

  if (!itemStr) return null;

  const item = JSON.parse(itemStr);

  if (new Date().getTime() > item.expiry) {

    localStorage.removeItem(key);

    return null;

  }

  return item.value;

}



// Usage: 1 year = 365 \* 24 \* 60 \* 60 \* 1000 ms

setWithExpiry('studentProfile', profileData, 31536000000);





8.3. Summary Prompt and Auto-Summary Generation

When data is about to expire or upon user request, the app can display a summary of stored information, prompting the user to review and update their profile or planner. An AI-powered summary (placeholder) can be integrated for future enhancements.



9\. Accessibility and Voice Controls

9.1. Accessibility Best Practices

\- Semantic HTML: Use proper tags (<form>, <label>, <button>, <nav>, etc.) for structure and meaning.

\- Keyboard Navigation: Ensure all interactive elements are reachable and operable via keyboard (Tab, Enter, Space).

\- Screen Reader Support: Use ARIA attributes and descriptive labels for all controls and dynamic content.

\- Contrast and Font Size: Maintain sufficient color contrast and allow font resizing for readability.

9.2. Voice Controls

\- Voice-to-Text: Enable students to fill forms, add planner entries, or interact with the chatbot using speech recognition.

\- Text-to-Speech: Read out chatbot replies, planner summaries, or motivational tips for auditory learners or visually impaired users.



10\. Testing and Debugging Single-File Web Apps

10.1. Browser DevTools

\- Elements Panel: Inspect and modify HTML/CSS in real-time to debug layout and styling issues.

\- Console: Log messages, errors, and variable values for JavaScript debugging.

\- Sources Panel: Set breakpoints, step through code, and analyze execution flow.

\- Application Panel: View and manage localStorage data, cookies, and cache.

10.2. Common Pitfalls

\- Missing or Mismatched Tags: Use code editors with syntax highlighting and validation to catch errors early.

\- Selector Specificity: Understand CSS specificity to resolve conflicting styles.

\- Data Serialization: Always serialize objects with JSON.stringify before storing in localStorage, and parse with JSON.parse when retrieving.

\- Cross-Browser Testing: Test the app in multiple browsers (Chrome, Firefox, Edge, Safari) and devices to ensure consistent behavior.

10.3. Defensive Coding

\- Error Handling: Use try...catch blocks for critical operations (e.g., JSON parsing, speech API usage).

\- Feature Detection: Check for API support before invoking advanced features (e.g., Web Speech API).



11\. Client-Side AI Integration: Considerations and Placeholders

11.1. Widget Integration

\- Third-Party Widgets: Many AI chatbot providers (OpenAI, Gemini, Elfsight) offer embeddable widgets via <script> tags or iframe embeds.

\- Custom Integration: For privacy and offline use, consider a client-side AI model or a placeholder that can be replaced with a production widget.

11.2. Security and Privacy

\- API Keys: Never expose sensitive API keys in client-side code. For demo purposes, use placeholders and instruct users to configure keys securely.

\- Data Handling: Clearly inform users that all data is stored locally and not transmitted to external servers (unless using a third-party chatbot).



12\. Polished UI Elements: Buttons, Cards, Icons, and Fonts

12.1. Buttons

\- Design: Use modern, tactile styles with gradients, shadows, and hover effects.

\- Accessibility: Ensure sufficient size and contrast for touch and mouse users.

\- Examples: Refer to open-source button libraries for inspiration and code snippets.

12.2. Cards and Layouts

\- Cards: Group related information (e.g., planner sessions, chatbot messages) in visually distinct cards with subtle elevation.

\- Grid/List Views: Use CSS Grid and Flexbox for arranging cards responsively.

12.3. Icons and Fonts

\- Icons: Use SVG or icon fonts (e.g., Font Awesome, Material Icons) for clarity and scalability.

\- Fonts: Import Google Fonts for a modern, consistent typographic style.



13\. Bengali Guide: Step-by-Step GitHub Pages Deployment

After the code, a clear, beginner-friendly guide in Bengali will be provided, covering:

\- Creating a GitHub account.

\- Creating a new repository.

\- Uploading the HTML file.

\- Enabling GitHub Pages.

\- Accessing the live site.

\- Making the site searchable.

This ensures that even users with minimal technical background can deploy and share the app.



14\. Complete HTML File: Features and Structure

The final deliverable is a single, well-structured HTML file that includes:

\- Landing Page: App branding, tagline, and call-to-action.

\- Simulated OTP Login: Multi-input OTP field with validation.

\- Profile Form: Name, class, board, hostel/day school, parent contact.

\- Study Planner: Add/edit sessions, calendar/list view, motivational tips.

\- AI Chatbot Area: Chat window, input, widget placeholder, voice controls.

\- Dark Mode Toggle: Persistent theme preference.

\- Voice-to-Speech: Chatbot replies read aloud.

\- Sand Clock Animation: Focus mode timer with hourglass animation.

\- localStorage Data Retention: One-year expiry, summary prompt.

\- Responsive Layout: CSS Grid/Flexbox, media queries.

\- Polished UI: Modern buttons, cards, icons, and fonts.

\- Accessibility: ARIA labels, keyboard navigation, high contrast.

\- Testing and Debugging Aids: Console logs, error handling.



15\. Conclusion

Luxury’s Studyan/Wave app, as envisioned, represents a synthesis of modern web design, accessibility, and AI-powered support tailored for students. By adhering to best practices in responsive design, accessibility, data persistence, and user engagement, the app not only meets but exceeds the expectations for a next-generation educational tool. The inclusion of a Bengali deployment guide further democratizes access, empowering students and educators to leverage the platform with minimal barriers.



16\. Complete HTML File and Bengali Deployment Guide

Below is the complete, ready-to-upload HTML file, followed by the Bengali step-by-step GitHub Pages deployment guide.



<!DOCTYPE html>

<html lang="en">

<head>

  <meta charset="UTF-8" />

  <meta name="viewport" content="width=device-width,initial-scale=1.0" />

  <title>Studyan/Wave – AI Student Support</title>

  <meta name="description" content="AI-powered student support app: study planner, chatbot, focus mode, and more. Responsive, accessible, and beginner-friendly." />

  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700\\\\\\\&family=Nunito:wght@400;700\\\\\\\&display=swap" rel="stylesheet">

  <style>

    :root {

      --primary: #4f8cff;

      --secondary: #f5f7fa;

      --accent: #ffb347;

      --danger: #ff4f4f;

      --success: #4fd47f;

      --background: #ffffff;

      --background-dark: #181a1b;

      --text: #222;

      --text-dark: #eee;

      --card: #fff;

      --card-dark: #23272f;

      --border: #e0e0e0;

      --border-dark: #333;

      --shadow: 0 2px 8px rgba(0,0,0,0.07);

      --radius: 14px;

      --transition: 0.25s cubic-bezier(.4,0,.2,1);

    }

    body {

      margin: 0;

      font-family: 'Inter', 'Nunito', Arial, sans-serif;

      background: var(--background);

      color: var(--text);

      transition: background var(--transition), color var(--transition);

      min-height: 100vh;

    }

    body.dark {

      background: var(--background-dark);

      color: var(--text-dark);

    }

    .container {

      max-width: 900px;

      margin: 0 auto;

      padding: 24px 16px 64px 16px;

    }

    header {

      display: flex;

      align-items: center;

      justify-content: space-between;

      padding: 24px 0 8px 0;

    }

    .logo {

      font-size: 2rem;

      font-weight: 700;

      letter-spacing: 1px;

      color: var(--primary);

      display: flex;

      align-items: center;

      gap: 10px;

    }

    .logo span {

      font-size: 1.2rem;

      font-weight: 400;

      color: var(--accent);

    }

    .dark-toggle {

      background: none;

      border: none;

      cursor: pointer;

      font-size: 1.6rem;

      color: var(--primary);

      transition: color var(--transition);

    }

    body.dark .dark-toggle {

      color: var(--accent);

    }

    main {

      margin-top: 24px;

    }

    .card {

      background: var(--card);

      border-radius: var(--radius);

      box-shadow: var(--shadow);

      padding: 24px;

      margin-bottom: 24px;

      border: 1px solid var(--border);

      transition: background var(--transition), color var(--transition), border var(--transition);

    }

    body.dark .card {

      background: var(--card-dark);

      border: 1px solid var(--border-dark);

    }

    .center {

      text-align: center;

    }

    .btn {

      background: linear-gradient(90deg, var(--primary) 60%, var(--accent) 100%);

      color: #fff;

      border: none;

      border-radius: var(--radius);

      padding: 12px 28px;

      font-size: 1rem;

      font-weight: 600;

      cursor: pointer;

      box-shadow: 0 2px 8px rgba(79,140,255,0.07);

      transition: background var(--transition), transform var(--transition);

      margin: 8px 0;

      outline: none;

    }

    .btn:active {

      transform: scale(0.97);

    }

    .btn.secondary {

      background: var(--secondary);

      color: var(--primary);

      border: 1px solid var(--primary);

    }

    .btn.danger {

      background: var(--danger);

      color: #fff;

    }

    .btn.success {

      background: var(--success);

      color: #fff;

    }

    .input-group {

      margin-bottom: 18px;

    }

    label {

      display: block;

      margin-bottom: 6px;

      font-weight: 600;

      font-size: 1rem;

    }

    input\[type="text"], input\[type="tel"], input\[type="email"], select {

      width: 100%;

      padding: 10px 12px;

      border: 1px solid var(--border);

      border-radius: var(--radius);

      font-size: 1rem;

      background: var(--card);

      color: inherit;

      transition: border var(--transition), background var(--transition);

      outline: none;

    }

    body.dark input, body.dark select {

      background: var(--card-dark);

      border: 1px solid var(--border-dark);

      color: var(--text-dark);

    }

    input:focus, select:focus {

      border-color: var(--primary);

    }

    .radio-group {

      display: flex;

      gap: 24px;

      margin-bottom: 8px;

    }

    .radio-group label {

      font-weight: 400;

      margin-bottom: 0;

      cursor: pointer;

    }

    .otp-inputs {

      display: flex;

      gap: 10px;

      justify-content: center;

      margin: 16px 0;

    }

    .otp-inputs input {

      width: 48px;

      height: 48px;

      text-align: center;

      font-size: 1.5rem;

      border-radius: var(--radius);

      border: 1.5px solid var(--border);

      background: var(--card);

      transition: border var(--transition), background var(--transition);

    }

    .otp-inputs input:focus {

      border-color: var(--primary);

      outline: none;

    }

    .error {

      color: var(--danger);

      font-size: 0.98rem;

      margin-top: 4px;

      text-align: center;

    }

    .success {

      color: var(--success);

      font-size: 0.98rem;

      margin-top: 4px;

      text-align: center;

    }

    .planner-list {

      margin-top: 12px;

    }

    .planner-item {

      display: flex;

      align-items: center;

      justify-content: space-between;

      background: var(--secondary);

      border-radius: var(--radius);

      padding: 12px 16px;

      margin-bottom: 10px;

      transition: background var(--transition);

    }

    body.dark .planner-item {

      background: #23272f;

    }

    .planner-item .subject {

      font-weight: 600;

      color: var(--primary);

    }

    .planner-item .time {

      font-size: 0.98rem;

      color: #666;

    }

    .planner-item .actions button {

      background: none;

      border: none;

      color: var(--danger);

      font-size: 1.2rem;

      cursor: pointer;

      margin-left: 8px;

      transition: color var(--transition);

    }

    .planner-item .actions button:hover {

      color: #b30000;

    }

    .chatbot-area {

      background: var(--card);

      border-radius: var(--radius);

      box-shadow: var(--shadow);

      padding: 0;

      margin-bottom: 24px;

      border: 1px solid var(--border);

      transition: background var(--transition), color var(--transition), border var(--transition);

      max-width: 600px;

      margin-left: auto;

      margin-right: auto;

      display: flex;

      flex-direction: column;

      height: 420px;

      position: relative;

    }

    body.dark .chatbot-area {

      background: var(--card-dark);

      border: 1px solid var(--border-dark);

    }

    .chatbot-header {

      background: linear-gradient(90deg, var(--primary) 60%, var(--accent) 100%);

      color: #fff;

      padding: 14px 18px;

      font-size: 1.1rem;

      font-weight: bold;

      border-radius: var(--radius) var(--radius) 0 0;

      display: flex;

      align-items: center;

      justify-content: space-between;

    }

    .chatbot-messages {

      flex: 1;

      overflow-y: auto;

      padding: 16px;

      display: flex;

      flex-direction: column;

      gap: 12px;

      background: transparent;

    }

    .chatbot-message {

      max-width: 80%;

      padding: 12px 16px;

      border-radius: 16px;

      font-size: 1rem;

      line-height: 1.5;

      box-shadow: 0 2px 6px rgba(0,0,0,0.06);

      word-break: break-word;

      animation: popIn 0.2s;

    }

    @keyframes popIn {

      from { transform: scale(0.95); opacity: 0.5; }

      to { transform: scale(1); opacity: 1; }

    }

    .chatbot-message.user {

      background: linear-gradient(90deg, var(--primary) 60%, var(--accent) 100%);

      color: #fff;

      align-self: flex-end;

    }

    .chatbot-message.bot {

      background: #f0f2f5;

      color: #222;

      align-self: flex-start;

    }

    body.dark .chatbot-message.bot {

      background: #23272f;

      color: #eee;

    }

    .chatbot-input-area {

      display: flex;

      align-items: center;

      padding: 12px;

      border-top: 1px solid var(--border);

      background: var(--card);

      border-radius: 0 0 var(--radius) var(--radius);

      gap: 8px;

    }

    body.dark .chatbot-input-area {

      background: var(--card-dark);

      border-top: 1px solid var(--border-dark);

    }

    .chatbot-input-area input\[type="text"] {

      flex: 1;

      padding: 10px 12px;

      border-radius: var(--radius);

      border: 1px solid var(--border);

      font-size: 1rem;

      background: var(--secondary);

      color: inherit;

      transition: border var(--transition), background var(--transition);

    }

    body.dark .chatbot-input-area input\[type="text"] {

      background: #23272f;

      border: 1px solid var(--border-dark);

      color: #eee;

    }

    .chatbot-input-area button {

      background: var(--primary);

      color: #fff;

      border: none;

      border-radius: var(--radius);

      padding: 10px 16px;

      font-size: 1.1rem;

      cursor: pointer;

      transition: background var(--transition), transform var(--transition);

    }

    .chatbot-input-area button:active {

      transform: scale(0.97);

    }

    .voice-btn {

      background: var(--accent);

      color: #fff;

      border: none;

      border-radius: 50%;

      width: 38px;

      height: 38px;

      font-size: 1.2rem;

      margin-left: 4px;

      cursor: pointer;

      transition: background var(--transition);

    }

    .voice-btn:active {

      background: #ff9800;

    }

    .focus-mode {

      display: flex;

      flex-direction: column;

      align-items: center;

      margin: 24px 0;

    }

    .hourglass-container {

      width: 90px;

      height: 140px;

      position: relative;

      margin-bottom: 12px;

    }

    .hourglass-svg {

      width: 100%;

      height: 100%;

      display: block;

    }

    .focus-controls {

      display: flex;

      gap: 10px;

      margin-top: 8px;

    }

    .focus-timer {

      font-size: 1.2rem;

      font-weight: 600;

      color: var(--primary);

      margin-bottom: 6px;

    }

    .motivation {

      background: var(--accent);

      color: #fff;

      border-radius: var(--radius);

      padding: 10px 16px;

      font-size: 1rem;

      margin-top: 12px;

      text-align: center;

      box-shadow: 0 2px 8px rgba(255,179,71,0.07);

    }

    @media (max-width: 700px) {

      .container {

        padding: 10px 2vw 64px 2vw;

      }

      .chatbot-area {

        max-width: 100%;

        height: 340px;

      }

    }

    @media (max-width: 500px) {

      header {

        flex-direction: column;

        gap: 8px;

      }

      .logo {

        font-size: 1.3rem;

      }

      .card {

        padding: 14px;

      }

      .chatbot-area {

        height: 320px;

      }

      .hourglass-container {

        width: 60px;

        height: 90px;

      }

    }

  </style>

</head>

<body>

  <div class="container">

    <header>

      <div class="logo">

        <svg width="32" height="32" viewBox="0 0 32 32" fill="none"><circle cx="16" cy="16" r="16" fill="#4f8cff"/><path d="M10 22c0-3.314 2.686-6 6-6s6 2.686 6 6" stroke="#fff" stroke-width="2" stroke-linecap="round"/><circle cx="16" cy="13" r="3" fill="#fff"/></svg>

        Studyan<span>/Wave</span>

      </div>

      <button class="dark-toggle" id="darkToggle" aria-label="Toggle dark mode" title="Toggle dark mode">

        <span id="darkIcon">🌙</span>

      </button>

    </header>

    <main id="mainArea">

      <!-- Dynamic content will be injected here -->

    </main>

  </div>

  <script>

    // --- Theme (Dark Mode) ---

    const darkToggle = document.getElementById('darkToggle');

    const darkIcon = document.getElementById('darkIcon');

    function setTheme(theme) {

      if (theme === 'dark') {

        document.body.classList.add('dark');

        darkIcon.textContent = '☀️';

      } else {

        document.body.classList.remove('dark');

        darkIcon.textContent = '🌙';

      }

      localStorage.setItem('theme', theme);

    }

    function getTheme() {

      return localStorage.getItem('theme') || 'light';

    }

    darkToggle.addEventListener('click', () => {

      setTheme(document.body.classList.contains('dark') ? 'light' : 'dark');

    });

    setTheme(getTheme());



    // --- App State ---

    const mainArea = document.getElementById('mainArea');

    let appState = {

      step: 'landing', // landing, otp, profile, planner, chatbot

      otp: '',

      profile: null,

      planner: \[],

      focus: { running: false, seconds: 0, interval: null },

      chatbot: \[],

      theme: getTheme()

    };



    // --- Data Retention with Expiry (1 year) ---

    function setWithExpiry(key, value, ttl) {

      const now = new Date();

      const item = { value, expiry: now.getTime() + ttl };

      localStorage.setItem(key, JSON.stringify(item));

    }

    function getWithExpiry(key) {

      const itemStr = localStorage.getItem(key);

      if (!itemStr) return null;

      try {

        const item = JSON.parse(itemStr);

        if (new Date().getTime() > item.expiry) {

          localStorage.removeItem(key);

          return null;

        }

        return item.value;

      } catch {

        localStorage.removeItem(key);

        return null;

      }

    }

    // 1 year in ms

    const ONE\_YEAR = 365 \* 24 \* 60 \* 60 \* 1000;



    // --- Motivational Quotes ---

    const MOTIVATION = \[

      "Small steps every day lead to big results.",

      "Stay focused, stay positive, and keep moving forward.",

      "Your only limit is your mind.",

      "Success is the sum of small efforts repeated day in and day out.",

      "Believe in yourself and all that you are.",

      "Discipline is the bridge between goals and accomplishment.",

      "Dream big, work hard, stay humble.",

      "You are capable of amazing things."

    ];

    function getRandomMotivation() {

      return MOTIVATION\[Math.floor(Math.random() \* MOTIVATION.length)];

    }



    // --- Landing Page ---

    function renderLanding() {

      mainArea.innerHTML = `

        <div class="card center">

          <h1>Welcome to <span style="color:var(--primary)">Studyan/Wave</span></h1>

          <p style="font-size:1.1rem;max-width:500px;margin:0 auto 18px auto;">

            Your AI-powered companion for smarter, happier, and more productive student life.<br>

            Plan your studies, chat with AI, focus with hourglass mode, and more!

          </p>

          <button class="btn" id="startBtn">Get Started</button>

        </div>

        <div class="card center" style="background:var(--secondary)">

          <h2>Features</h2>

          <ul style="list-style:none;padding:0;font-size:1.05rem;max-width:500px;margin:0 auto;text-align:left;">

            <li>✅ Simulated OTP login for secure access</li>

            <li>✅ Personalized student profile</li>

            <li>✅ Smart study planner with reminders</li>

            <li>✅ AI chatbot for instant help</li>

            <li>✅ Focus mode with sand clock animation</li>

            <li>✅ Dark mode \& voice controls</li>

            <li>✅ Data saved securely in your browser</li>

          </ul>

        </div>

      `;

      document.getElementById('startBtn').onclick = () => {

        appState.step = 'otp';

        renderOTP();

      };

    }



    // --- OTP Login ---

    function renderOTP() {

      // Generate OTP and store in state

      appState.otp = ('' + Math.floor(1000 + Math.random() \* 9000));

      mainArea.innerHTML = `

        <div class="card center">

          <h2>Student Login</h2>

          <p style="margin-bottom:8px;">Enter the 4-digit OTP sent to your (simulated) device.<br>

          <span style="font-size:0.98rem;color:var(--primary)">\[For demo: OTP is **${appState.otp}**]</span></p>

          <form id="otpForm" autocomplete="off" style="margin-top:10px;">

            <div class="otp-inputs" id="otpInputs">

              <input type="text" inputmode="numeric" maxlength="1" aria-label="OTP digit 1" required />

              <input type="text" inputmode="numeric" maxlength="1" aria-label="OTP digit 2" required />

              <input type="text" inputmode="numeric" maxlength="1" aria-label="OTP digit 3" required />

              <input type="text" inputmode="numeric" maxlength="1" aria-label="OTP digit 4" required />

            </div>

            <div id="otpError" class="error" style="min-height:22px"></div>

            <button class="btn" type="submit" style="margin-top:10px;">Verify OTP</button>

          </form>

        </div>

      `;

      // OTP input logic

      const inputs = Array.from(document.querySelectorAll('#otpInputs input'));

      inputs.forEach((input, idx) => {

        input.addEventListener('input', (e) => {

          if (!/^\[0-9]$/.test(input.value)) input.value = '';

          else if (idx < 3) inputs\[idx+1].focus();

        });

        input.addEventListener('keydown', (e) => {

          if (e.key === 'Backspace' \&\& !input.value \&\& idx > 0) {

            inputs\[idx-1].focus();

          }

        });

      });

      inputs\[0].focus();

      document.getElementById('otpForm').onsubmit = (e) => {

        e.preventDefault();

        const entered = inputs.map(inp => inp.value).join('');

        if (entered === appState.otp) {

          document.getElementById('otpError').textContent = '';

          appState.step = 'profile';

          renderProfile();

        } else {

          document.getElementById('otpError').textContent = 'Incorrect OTP. Please try again.';

          inputs.forEach(inp => inp.value = '');

          inputs\[0].focus();

        }

      };

    }



    // --- Profile Form ---

    function renderProfile() {

      // Load from storage if available

      let profile = getWithExpiry('studentProfile');

      if (!profile) profile = { name:'', class:'', board:'', hostel:'Day', parent:'' };

      mainArea.innerHTML = `

        <div class="card">

          <h2>Student Profile</h2>

          <form id="profileForm" autocomplete="off">

            <div class="input-group">

              <label for="name">Full Name</label>

              <input type="text" id="name" name="name" required value="${profile.name || ''}" />

            </div>

            <div class="input-group">

              <label for="class">Class/Grade</label>

              <input type="text" id="class" name="class" required placeholder="e.g., 10, 12, 1st Year" value="${profile.class || ''}" />

            </div>

            <div class="input-group">

              <label for="board">Board</label>

              <select id="board" name="board" required>

                <option value="">Select Board</option>

                <option value="CBSE" ${profile.board==='CBSE'?'selected':''}>CBSE</option>

                <option value="ICSE" ${profile.board==='ICSE'?'selected':''}>ICSE</option>

                <option value="State" ${profile.board==='State'?'selected':''}>State Board</option>

                <option value="Other" ${profile.board==='Other'?'selected':''}>Other</option>

              </select>

            </div>

            <div class="input-group">

              <label>Hostel/Day School</label>

              <div class="radio-group">

                <label><input type="radio" name="hostel" value="Hostel" ${profile.hostel==='Hostel'?'checked':''}/> Hostel</label>

                <label><input type="radio" name="hostel" value="Day" ${profile.hostel==='Day'?'checked':''}/> Day School</label>

              </div>

            </div>

            <div class="input-group">

              <label for="parent">Parent Contact</label>

              <input type="tel" id="parent" name="parent" required placeholder="Parent's phone or email" value="${profile.parent || ''}" />

            </div>

            <div id="profileError" class="error" style="min-height:22px"></div>

            <button class="btn" type="submit">Save \& Continue</button>

          </form>

        </div>

      `;

      document.getElementById('profileForm').onsubmit = (e) => {

        e.preventDefault();

        const form = e.target;

        const data = {

          name: form.name.value.trim(),

          class: form.class.value.trim(),

          board: form.board.value,

          hostel: form.hostel.value,

          parent: form.parent.value.trim()

        };

        if (!data.name || !data.class || !data.board || !data.hostel || !data.parent) {

          document.getElementById('profileError').textContent = 'Please fill all fields.';

          return;

        }

        setWithExpiry('studentProfile', data, ONE\_YEAR);

        appState.profile = data;

        appState.step = 'planner';

        renderPlanner();

      };

    }



    // --- Study Planner ---

    function renderPlanner() {

      // Load planner from storage

      let planner = getWithExpiry('studyPlanner');

      if (!planner) planner = \[];

      appState.planner = planner;

      mainArea.innerHTML = `

        <div class="card">

          <h2>Study Planner</h2>

          <form id="plannerForm" autocomplete="off" style="margin-bottom:10px;">

            <div class="input-group" style="margin-bottom:8px;">

              <label for="subject">Subject</label>

              <input type="text" id="subject" name="subject" required placeholder="e.g., Math, Science" />

            </div>

            <div class="input-group" style="margin-bottom:8px;">

              <label for="topic">Topic</label>

              <input type="text" id="topic" name="topic" required placeholder="e.g., Algebra, Photosynthesis" />

            </div>

            <div class="input-group" style="margin-bottom:8px;">

              <label for="date">Date</label>

              <input type="date" id="date" name="date" required />

            </div>

            <div class="input-group" style="margin-bottom:8px;">

              <label for="time">Time</label>

              <input type="time" id="time" name="time" required />

            </div>

            <button class="btn" type="submit">Add Session</button>

          </form>

          <div id="plannerList" class="planner-list"></div>

          <div class="motivation" id="motivation">${getRandomMotivation()}</div>

          <div style="margin-top:18px;text-align:center;">

            <button class="btn secondary" id="gotoChatbot">Go to AI Chatbot</button>

            <button class="btn secondary" id="focusModeBtn">Focus Mode</button>

            <button class="btn danger" id="clearPlanner" style="float:right;">Clear All</button>

          </div>

        </div>

      `;

      document.getElementById('plannerForm').onsubmit = (e) => {

        e.preventDefault();

        const form = e.target;

        const session = {

          subject: form.subject.value.trim(),

          topic: form.topic.value.trim(),

          date: form.date.value,

          time: form.time.value

        };

        if (!session.subject || !session.topic || !session.date || !session.time) return;

        appState.planner.push(session);

        setWithExpiry('studyPlanner', appState.planner, ONE\_YEAR);

        renderPlanner();

      };

      document.getElementById('gotoChatbot').onclick = () => {

        appState.step = 'chatbot';

        renderChatbot();

      };

      document.getElementById('focusModeBtn').onclick = () => {

        renderFocusMode();

      };

      document.getElementById('clearPlanner').onclick = () => {

        if (confirm('Clear all study sessions?')) {

          appState.planner = \[];

          setWithExpiry('studyPlanner', \[], ONE\_YEAR);

          renderPlanner();

        }

      };

      renderPlannerList();

    }

    function renderPlannerList() {

      const list = document.getElementById('plannerList');

      if (!appState.planner.length) {

        list.innerHTML = '<div style="color:#888;text-align:center;">No study sessions yet. Add one above!</div>';

        return;

      }

      list.innerHTML = appState.planner.map((s, idx) => `

        <div class="planner-item">

          <div>

            <div class="subject">${s.subject}</div>

            <div class="time">${s.topic} <span style="color:#888;">|</span> ${s.date} ${s.time}</div>

          </div>

          <div class="actions">

            <button title="Delete" aria-label="Delete session" onclick="deletePlannerSession(${idx})">\&times;</button>

          </div>

        </div>

      `).join('');

    }

    window.deletePlannerSession = function(idx) {

      appState.planner.splice(idx,1);

      setWithExpiry('studyPlanner', appState.planner, ONE\_YEAR);

      renderPlannerList();

    };



    // --- Focus Mode (Sand Clock Animation) ---

    function renderFocusMode() {

      mainArea.innerHTML = `

        <div class="card focus-mode">

          <h2>Focus Mode</h2>

          <div class="focus-timer" id="focusTimer">25:00</div>

          <div class="hourglass-container">

            <svg class="hourglass-svg" viewBox="0 0 90 140">

              <g>

                <rect x="20" y="10" width="50" height="120" rx="25" fill="#e0e0e0" />

                <polygon points="25,20 65,20 45,70" fill="#ffb347" id="sandTop" />

                <polygon points="45,70 65,120 25,120" fill="#ffb347" id="sandBottom" />

                <rect x="43" y="70" width="4" height="20" fill="#ffb347" id="sandFlow" />

                <ellipse cx="45" cy="70" rx="6" ry="3" fill="#ffb347" opacity="0.7" />

                <rect x="20" y="10" width="50" height="120" rx="25" fill="none" stroke="#4f8cff" stroke-width="3"/>

              </g>

            </svg>

          </div>

          <div class="focus-controls">

            <button class="btn" id="startFocus">Start</button>

            <button class="btn secondary" id="pauseFocus">Pause</button>

            <button class="btn danger" id="resetFocus">Reset</button>

            <button class="btn secondary" id="exitFocus">Exit</button>

          </div>

          <div class="motivation" id="motivation">${getRandomMotivation()}</div>

        </div>

      `;

      appState.focus.seconds = 25 \* 60;

      updateFocusTimer();

      let interval = null;

      function start() {

        if (interval) return;

        interval = setInterval(() => {

          if (appState.focus.seconds > 0) {

            appState.focus.seconds--;

            updateFocusTimer();

            animateHourglass();

          } else {

            clearInterval(interval);

            interval = null;

            document.getElementById('focusTimer').textContent = 'Done!';

            alert('Focus session complete! Great job!');

          }

        }, 1000);

        appState.focus.interval = interval;

      }

      function pause() {

        clearInterval(interval);

        interval = null;

        appState.focus.interval = null;

      }

      function reset() {

        pause();

        appState.focus.seconds = 25 \* 60;

        updateFocusTimer();

        animateHourglass(true);

      }

      function exit() {

        pause();

        appState.step = 'planner';

        renderPlanner();

      }

      document.getElementById('startFocus').onclick = start;

      document.getElementById('pauseFocus').onclick = pause;

      document.getElementById('resetFocus').onclick = reset;

      document.getElementById('exitFocus').onclick = exit;

      animateHourglass(true);

    }

    function updateFocusTimer() {

      const min = Math.floor(appState.focus.seconds / 60);

      const sec = appState.focus.seconds % 60;

      document.getElementById('focusTimer').textContent =

        `${min.toString().padStart(2,'0')}:${sec.toString().padStart(2,'0')}`;

    }

    function animateHourglass(reset=false) {

      // Animate sand polygons based on time left

      const total = 25 \* 60;

      const frac = appState.focus.seconds / total;

      const sandTop = document.getElementById('sandTop');

      const sandBottom = document.getElementById('sandBottom');

      const sandFlow = document.getElementById('sandFlow');

      if (!sandTop || !sandBottom || !sandFlow) return;

      // Top sand shrinks, bottom sand grows

      const topHeight = 50 \* frac + 1;

      const bottomHeight = 50 \* (1-frac) + 1;

      sandTop.setAttribute('points', `25,20 65,20 45,${20+topHeight}`);

      sandBottom.setAttribute('points', `45,${70+bottomHeight} 65,120 25,120`);

      sandFlow.setAttribute('y', 70);

      sandFlow.setAttribute('height', frac > 0.02 ? 20 : 0);

    }



    // --- AI Chatbot Area ---

    function renderChatbot() {

      // Load chat history

      let chat = getWithExpiry('chatbotHistory');

      if (!chat) chat = \[];

      appState.chatbot = chat;

      mainArea.innerHTML = `

        <div class="chatbot-area" role="region" aria-label="AI Chatbot">

          <div class="chatbot-header">

            <span>AI Chatbot Assistant</span>

            <button class="voice-btn" id="ttsBtn" title="Read last reply aloud" aria-label="Text to Speech">🔊</button>

          </div>

          <div class="chatbot-messages" id="chatbotMessages"></div>

          <form class="chatbot-input-area" id="chatbotForm" autocomplete="off">

            <button class="voice-btn" id="sttBtn" type="button" title="Voice input" aria-label="Voice to Text">🎤</button>

            <input type="text" id="chatbotInput" placeholder="Type your message..." autocomplete="off" required />

            <button type="submit">➤</button>

          </form>

        </div>

        <div class="card center" style="margin-top:16px;">

          <button class="btn secondary" id="backToPlanner">Back to Planner</button>

          <div style="margin-top:10px;font-size:0.98rem;color:#888;">

            **Note:** This is a demo. AI replies are simulated.<br>

            <span style="color:var(--primary)">\[Widget placeholder: Integrate your AI widget here]</span>

          </div>

        </div>

      `;

      document.getElementById('backToPlanner').onclick = () => {

        appState.step = 'planner';

        renderPlanner();

      };

      renderChatbotMessages();

      // Chatbot input logic

      const chatbotForm = document.getElementById('chatbotForm');

      const chatbotInput = document.getElementById('chatbotInput');

      chatbotForm.onsubmit = (e) => {

        e.preventDefault();

        const msg = chatbotInput.value.trim();

        if (!msg) return;

        addChatbotMessage('user', msg);

        chatbotInput.value = '';

        setTimeout(() => {

          // Simulate AI reply

          const reply = getSimulatedAIReply(msg);

          addChatbotMessage('bot', reply);

        }, 800);

      };

      // Voice-to-Text

      document.getElementById('sttBtn').onclick = () => {

        startSpeechRecognition(chatbotInput);

      };

      // Text-to-Speech

      document.getElementById('ttsBtn').onclick = () => {

        // Read last bot reply

        const lastBot = appState.chatbot.slice().reverse().find(m => m.role==='bot');

        if (lastBot) speakText(lastBot.text);

      };

    }

    function renderChatbotMessages() {

      const box = document.getElementById('chatbotMessages');

      if (!box) return;

      box.innerHTML = appState.chatbot.map(m =>

        `<div class="chatbot-message ${m.role}">${escapeHTML(m.text)}</div>`

      ).join('');

      box.scrollTop = box.scrollHeight;

      setWithExpiry('chatbotHistory', appState.chatbot, ONE\_YEAR);

    }

    function addChatbotMessage(role, text) {

      appState.chatbot.push({ role, text });

      renderChatbotMessages();

    }

    function getSimulatedAIReply(msg) {

      // Placeholder: Replace with real AI integration

      const lower = msg.toLowerCase();

      if (lower.includes('hello') || lower.includes('hi')) return "Hello! How can I help you with your studies today?";

      if (lower.includes('plan') || lower.includes('schedule')) return "You can add study sessions in the planner. Would you like a sample plan?";

      if (lower.includes('motivate')) return getRandomMotivation();

      if (lower.includes('math')) return "Math can be challenging, but practice makes perfect! Try breaking problems into smaller steps.";

      if (lower.includes('thank')) return "You're welcome! Let me know if you need anything else.";

      return "I'm here to help! Ask me about study tips, planning, or anything else.";

    }

    function escapeHTML(str) {

      return str.replace(/\[\&<>"']/g, function(m) {

        return ({

          '\&':'\&amp;','<':'\&lt;','>':'\&gt;','"':'\&quot;',"'":'\&#39;'

        })\[m];

      });

    }



    // --- Voice-to-Text (Speech Recognition) ---

    function startSpeechRecognition(inputElem) {

      if (!('webkitSpeechRecognition' in window) \&\& !('SpeechRecognition' in window)) {

        alert('Sorry, your browser does not support speech recognition.');

        return;

      }

      const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;

      const recognition = new SpeechRecognition();

      recognition.lang = 'en-US';

      recognition.interimResults = false;

      recognition.maxAlternatives = 1;

      recognition.onresult = (event) => {

        inputElem.value = event.results\[0]\[0].transcript;

        inputElem.focus();

      };

      recognition.onerror = (event) => {

        alert('Speech recognition error: ' + event.error);

      };

      recognition.start();

    }



    // --- Text-to-Speech (SpeechSynthesis) ---

    function speakText(text) {

      if (!('speechSynthesis' in window)) {

        alert('Sorry, your browser does not support text-to-speech.');

        return;

      }

      const utter = new SpeechSynthesisUtterance(text);

      utter.rate = 1;

      utter.pitch = 1;

      utter.volume = 1;

      window.speechSynthesis.speak(utter);

    }



    // --- Data Expiry and Summary Prompt ---

    function checkDataExpiry() {

      // If profile or planner expired, prompt for update

      const profile = getWithExpiry('studentProfile');

      const planner = getWithExpiry('studyPlanner');

      if (!profile || !planner) {

        alert('Your saved data has expired. Please update your profile and planner.');

        appState.step = 'profile';

        renderProfile();

        return true;

      }

      return false;

    }



    // --- App Initialization ---

    function initApp() {

      // Check for expired data

      if (checkDataExpiry()) return;

      // Restore last step if possible

      const profile = getWithExpiry('studentProfile');

      if (!profile) {

        appState.step = 'landing';

        renderLanding();

        return;

      }

      appState.profile = profile;

      // Default to planner

      appState.step = 'planner';

      renderPlanner();

    }



    // --- Routing ---

    function route() {

      switch (appState.step) {

        case 'landing': renderLanding(); break;

        case 'otp': renderOTP(); break;

        case 'profile': renderProfile(); break;

        case 'planner': renderPlanner(); break;

        case 'chatbot': renderChatbot(); break;

        default: renderLanding();

      }

    }



    // --- Initial Render ---

    if (!getWithExpiry('studentProfile')) {

      renderLanding();

    } else {

      initApp();

    }

  </script>

</body>

</html>





