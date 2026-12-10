# The-Native
React native 
 Create app 
  npm create react :
   npx @react-native-community/cli@latest init Niku


  Run instructions for Android:
    • Have an Android emulator running (quickest way to get started), or a device connected.
    • cd "C:\Users\amit\Documents\GitHub\The-Native\Niku" && npx react-native run-android

  Run instructions for Windows:
    • See https://microsoft.github.io/react-native-windows for the latest up-to-date instructions.


20-Day React Native Learning Plan (Free)

Prerequisites: Basic JavaScript and React. If you're new to React, spend extra time on Days 2–3.
Time: About 2–3 hours a day. Build along with each day's example.

Free core resources

Official docs: reactnative.dev, docs.expo.dev, react.dev, reactnavigation.org
Full Stack Open (University of Helsinki, free, fullstackopen.com): strong on React and full-stack basics
Scrimba "Learn React" (free, about 15 hours, interactive)
Coursera, Meta React Native Specialization: free to audit
YouTube: JavaScript Mastery (free React Native full-stack crash course) and notJust.dev (free 8-hour Expo + Supabase food-ordering app course). Search these channel names to find the videos.
Week 1: Foundations

Day 1: Setup and first app

Install Node.js, then use Expo (npx create-expo-app). Install Expo Go on your phone.
Real-world example: Expo's default template app. Change the text and colors and reload.
Video: JavaScript Mastery RN crash course, first hour.

Day 2: JavaScript and components

ES6 (arrow functions, destructuring, modules), JSX, function components, props.
Example: a reusable ProductCard component that takes title, price, and image as props.

Day 3: State and hooks

useState, useEffect, useRef, and controlled inputs.
Example: a counter and a cart-quantity selector.
Docs: react.dev, "Managing State" and "Escape Hatches."

Day 4: Core components

View, Text, Image, ScrollView, Pressable, TextInput, Button.
Example: a profile screen with avatar, name, and bio.

Day 5: Layout and styling

Flexbox (flexDirection, justifyContent, alignItems), StyleSheet.create, Dimensions, and useWindowDimensions for responsive layouts.
Example: a responsive card grid that adapts to phone and tablet sizes.

Day 6: Navigation

Expo Router (file-based) or React Navigation: stack, tabs, and passing params.
Example: a three-tab app with a details screen opened from a list.
Docs: reactnavigation.org.

Day 7: Lists and performance basics

FlatList, SectionList, keyExtractor, React.memo, useCallback.
Example: a 10,000-item contact list that scrolls smoothly.
Mini-project: a "Notes" app with navigation and local list state.
Week 2: Real App Features

Day 8: Forms and input

TextInput props, KeyboardAvoidingView, Keyboard.dismiss, and validation.
Example: a sign-up form with email and password checks.

Day 9: Networking

fetch and axios, loading and error states, AbortController.
Example: a weather or news feed that fetches from a public API. Use a free key such as OpenWeather or NewsAPI.

Day 10: State management

Context API for simple cases, then Zustand or Redux Toolkit. Add TanStack Query for server data.
Example: a shopping cart shared across screens.

Day 11: Local storage

AsyncStorage for simple data, expo-secure-store for tokens, and MMKV for fast storage.
Example: save a "dark mode" preference and a user's login token.

Day 12: Device APIs (Expo)

expo-camera, expo-location, expo-image-picker, expo-notifications.
Example: a photo uploader that lets users take or choose a picture.

Day 13: Animations and gestures

Animated API, react-native-reanimated, and react-native-gesture-handler.
Example: a swipe-to-delete row and a bouncing "add to cart" button.

Day 14: Platform differences and native code

Platform.OS, Platform.select, platform-specific files (.ios.tsx, .android.tsx), and Expo config plugins.
Example: a header that looks different on iOS and Android.
Week 3: Production Skills

Day 15: Authentication

Login and sign-up flow, token storage, protected routes that redirect logged-out users.
Example: a "Login → Home" flow with a logout button.

Day 16: Backend integration

Firebase, Supabase, or Appwrite for auth, database, and storage.
Video: notJust.dev Expo + Supabase course.

Day 17: Testing

Jest and React Native Testing Library for components. Maestro or Detox for end-to-end tests.
Example: test that a login button is disabled until the form is valid.

Day 18: Performance and debugging

React DevTools, Hermes, the React Native profiler, reducing re-renders, and image optimization.
Example: find and fix a list that re-renders on every keystroke.

Day 19: Building and releasing

EAS Build, EAS Submit, OTA updates with EAS Update, app store requirements (icons, privacy policy, screenshots).
Docs: docs.expo.dev/build and docs.expo.dev/submit.

Day 20: Capstone and reading real code

Build a full app of your choice (suggestion: a task manager with login, cloud sync, and push notifications).
Then read one real open-source codebase (see the list below) and write down three patterns you noticed and would reuse.





https://xd.adobe.com/view/2b2e1d7f-283c-44f7-bbc7-758622c7d235-7e7d/specs/

https://xd.adobe.com/view/ea488b22-9e03-487b-b116-3c7220aba540-bf1b/

https://xd.adobe.com/view/02a13f84-f577-44f3-8b9d-84606e9efa3f-57f2/screen/ab927aee-bcf1-4d5a-b658-00a4dd83c2d4