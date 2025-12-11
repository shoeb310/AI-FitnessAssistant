<h1 align="center"> AI Fitness Assistant</h1>

A modern, AI-powered fitness companion that generates personalized workouts, diet plans, and real-time voice-based guidance. Built using Next.js, Vapi Voice AI, Gemini LLM, Clerk Authentication, and Convex Database.

---

## **✨ Highlights**

- **Next.js**, **React**, **Tailwind CSS**, **Shadcn UI**
- **Voice AI Assistant** powered by **Vapi**
- **Program Generation** powered by **Gemini AI**
- **Custom Diet & Workout Plans**
- **Clerk Authentication** (Google, GitHub, Email)
- **Convex Real-Time Database**
- **Modern App Structure** (Client + Server Components)
- **Fully Responsive UI**

---

## **🔥 Features**

### **🎙️ Smart AI Voice Assistant**
Talk to your AI coach and share your fitness goals, injuries, lifestyle, and preferences.

### **🏋️ Personalized Workout Programs**
Automatically generates workout routines tailored to:
- Fitness level  
- Body goals  
- Injuries / limitations  
- Equipment availability  

### **🍽️ Customized Diet Plans**
Get diet programs based on:
- Allergies  
- Dietary restrictions  
- Daily calorie requirements  

### **🔐 Secure Authentication**
Seamless login via **Google**, **GitHub**, or **Email/Password** using **Clerk**.

### **📁 Program Management**
- Create multiple fitness programs  
- Most recent plan remains **active**
- Easily review old plans  

### **📱 Responsive UI**
Beautiful, minimal, and adaptive across all screen sizes.

## Setup .env file

```js
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

# Clerk Redirect URLs
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up

# Vapi Voice AI
NEXT_PUBLIC_VAPI_WORKFLOW_ID=
NEXT_PUBLIC_VAPI_API_KEY=

# Convex Database
CONVEX_DEPLOYMENT=
NEXT_PUBLIC_CONVEX_URL=
```

## Getting Started

1. Clone the repository
2. Install dependencies:

```shell
npm install
```

3. Set up your environment variables as shown above
4. Run the development server:

```shell
npm run dev
```

5. Open [http://localhost:3000](http://localhost:3000) in your browser

## Deployment

This application can be easily deployed to Vercel:

```shell
npm run build
npm run start
```

Or connect your GitHub repository to Vercel for automatic deployments.

## Technologies Used

- **Next.js**: React framework for building the frontend and API routes
- **Tailwind CSS & Shadcn UI**: For styling and UI components
- **Clerk**: Authentication and user management
- **Vapi**: Voice agent platform for conversational AI
- **Convex**: Real-time database
- **Gemini AI**: Large Language Model for generating personalized fitness programs


