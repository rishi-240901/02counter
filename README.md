# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.


✨✨What is react fiber 

 React Fiber — Easy & Deep Explanation
Sabse Pehle Samjho React Normally Kya Karta Hai

Suppose tumhare app me ye components hain:

App
 ├── Navbar
 ├── Sidebar
 ├── Hero
 ├── Products
 └── Footer

Ab agar ek choti si state change hoti hai:

setCounter(counter + 1)

Toh React ko check karna padta hai:

Kya change hua?
Kya update karna hai?

Ye process hoti hai:

Reconciliation
Old React Me Problem

Purana React kya karta tha?

Ek baar kaam start
↓
Pure UI ka calculation complete
↓
Tab browser ko control

Matlab:

No pause
No break
Problem Example

Suppose:

tum Instagram jaisa app bana rahe ho
bahut saare posts render ho rahe hain
user scroll bhi kar raha hai

Old React:

"Ruko pehle rendering complete karne do"

Tab tak:

❌ scrolling lag
❌ UI freeze
❌ animation stuck

React Fiber Aaya Kyu?

Fiber React ka new engine hai jo React ko smarter banata hai.

Fiber bolta hai:

"Saara kaam ek saath mat karo."
"Small pieces me karo."
Real Life Analogy
Old React

Socho teacher ko 1000 copies check karni hain.

Teacher:

Ek baar start
↓
Beech me kuch bhi ho
↓
Bas check karta rahega

Agar principal bula le?

❌ ignore

React Fiber

Fiber wala teacher:

20 copies check
↓
Pause
↓
Urgent kaam
↓
Phir continue

Yahi Fiber ka main idea hai.

Fiber Kya Karta Hai?

Fiber rendering ko:

✔ divide karta hai
✔ pause karta hai
✔ continue karta hai
✔ important tasks ko priority deta hai

Sabse Important Concept — Priority

Suppose app me do kaam hain:

Task 1
User button click
Task 2
Background me huge list render

Fiber kya karega?

Button click pehle
List baad me

Because user interaction more important hai.

Fiber Internally Kaise Kaam Karta Hai?

React har component ka ek object banata hai.

Usko bolte hain:

Fiber Node
Example
<App>
   <Navbar />
   <Hero />
</App>

Internally:

App Fiber
 ├── Navbar Fiber
 └── Hero Fiber

Har node me info hoti hai:

component ka type
props
state
parent
child
sibling
Jab State Change Hoti Hai

Example:

setCounter(counter + 1)

Tab kya hota hai?

STEP 1 — Update Request

React ko pata chalta:

Counter update hua
STEP 2 — Fiber Work Start

Fiber compare karta hai:

Old UI
vs
New UI
STEP 3 — Small Pieces

Fiber kaam ko chunks me todta hai:

Part 1
pause

Part 2
pause

Part 3
complete
STEP 4 — Priority Check

Agar beech me user click kare:

URGENT TASK

Fiber current work pause karke urgent task handle karta hai.

STEP 5 — Commit Phase

Finally React actual DOM update karta hai.

Screen update
Two Main Phases
1. Render Phase

Yaha React:

calculate karta hai
compare karta hai
prepare karta hai

✔ interrupt ho sakta hai

2. Commit Phase

Yaha actual browser DOM update hota hai.

❌ interrupt nahi hota

Because half DOM update dangerous hota.

Why Fiber Powerful Hai?

Because ab React kar sakta hai:

✔ Smooth Animations
✔ Better Scrolling
✔ Fast UI Response
✔ Concurrent Rendering

Multiple tasks intelligently handle.

Fiber and Hooks

Tumne ye use kiya:

const [counter, setCounter] = useState(0)

Jab:

setCounter(1)

call hota hai:

Fiber:

update queue banata hai
component ko re-render karta hai
UI update karta hai
Fiber and Virtual DOM

Bahut important confusion:

Virtual DOM

UI ki copy.

Fiber

Engine jo updates manage karta hai.

✨Reconcilation 

Reconciliation in React
Reconciliation React ka process hai jisme React decide karta hai:

“UI me kya change hua hai aur actual DOM me kya update karna hai.”

