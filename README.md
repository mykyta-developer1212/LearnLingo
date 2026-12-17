LearnLingo — Online Language Tutoring Platform

Project Overview

LearnLingo is a web application for an online language learning company that connects students with professional tutors. Users can browse available teachers, filter them by language, student proficiency level, and hourly rate, book trial lessons, and save favorite tutors to a private list.

Live Demo
• Live Deployment: https://learn-lingo-zw6e.vercel.app/

Tech Stack

• Frontend: React, React Router, TypeScript
• Build Tool: Vite
• Backend & Auth: Firebase Authentication, Firebase Realtime Database
• Forms & Validation: React Hook Form, Yup
• Styling: CSS Modules / Styled Components (Semantic & Valid Desktop Layout)
• Deployment: Vercel 

Application Pages

1. Home /
	• Highlights the key advantages and statistics of the platform.
	• Includes a primary Call-to-Action (CTA) button redirecting users to the Teachers catalog.
2. Teachers /teachers
	• Displays a paginated list of language tutors (4 cards per initial load).
	• Features a "Load more" button that queries Firebase Realtime Database to fetch the next batch of tutors.
	• Advanced Filtering (Bonus Feature): Filter teachers by:
		• Teaching language
		• Student knowledge level
		• Price per hour
3. Favorites /favorites (Private Route)
	• Accessible only to authenticated users.
	• Displays all teacher cards added to the user's favorites list, styled consistently with the Teachers page.


Core Features & Technical Specifications

Authentication & Modals

• Powered by Firebase Authentication (Registration, Login, Current User state persistence, Logout).
• Built with React Hook Form and Yup schema validation (all fields are required).
• Modal UX: All modals (Auth & Booking) close via the close (×) button, clicking on the backdrop, or pressing the Esc key.

Favorites system
• Unauthenticated users: clicking the "heart" icon displays a prompt indicating that this feature requires authentication.
• Authenticated Users: Clicking the "Heart" icon adds/removes the tutor from the user's favorites and toggles the icon's active state.
• Persistence: Favorite states remain intact after page reloads.
