# College Swipe

A React Native mobile app developed during my summer internship at the College Knowledge Foundation. The app helps high school students discover colleges using a dating-app-style swipe interface for quick, intuitive filtering.

Choosing which colleges to apply to is overwhelming. Students often browse endless lists, read paragraphs of information, and still struggle to narrow down their options. Traditional college search tools present too much information at once, leading to decision fatigue.

College Swipe presents colleges one at a time with key stats visible upfront. Students swipe right on schools they're interested in and left on ones that don't fit. The swiping mechanic makes the process feel less like research and more like discovery. Schools the student likes get saved to a list for deeper exploration later.

## My Role

I was responsible for frontend development and contributed to UI/UX design. This included:

- Building the account creation flow in React Native
- Creating Figma prototypes for the list page and school details views
- Collaborating with team members on overall app architecture

## Tech Stack

- Frontend: React Native, TypeScript
- Design: Figma
- Platform: Android

## Screenshots

The repository includes Figma files and a prototype screenshot showing the school details page design.

## What's Here

```
college-swipe-development/
├── AccountCreationPage/     # React Native app code
│   ├── App.tsx             # Main account creation screen
│   └── assets/             # Logo and images
├── List Page.pdf           # Design export
├── RM_List_Page_Draft1.fig # Figma source file
├── School Details/         # Additional design files
└── SchoolpagePrototypeScreenshot.png
```

## Code Sample

The `App.tsx` file demonstrates a clean React Native form implementation with:
- SafeAreaView for proper device padding
- ScrollView for form accessibility on smaller screens
- StyleSheet for organized component styling
- TextInput fields with appropriate keyboard types

## Internship Context

The College Knowledge Foundation works to make college more accessible to first-generation and underrepresented students. This app was conceived as a tool to make the initial college search process less intimidating and more engaging for students who might not have guidance counselors or family members familiar with the application process.

## Future Development

The version here represents my contributions during the internship. The full app would include:
- Complete swipe interface with college cards
- Backend integration for college data
- User preference learning
- Saved schools list with comparison features
