# Purpose

This section describes the user experience flow, navigation patterns, and interaction sequences within the application. It serves as a reference for developers, designers, and stakeholders to understand how users move through the application.

---

# App Screen Flow

The following diagram illustrates the complete user journey from initial launch to the primary app experience:

![Wireframe](https://github.com/ekambeer-grewal/Nurtured-by-Nature/blob/150d53854d9fcb5c1c654a0858f175491f29118b/assets/Screenshot%202025-12-15%20172100.png)

---

# Detailed Screen Descriptions

## 1. Splash Screen

**Purpose:**  
Brand introduction and initial app loading

**Elements:**
- App logo and name  
- Loading indicator  
- Background matching brand colors
- login/signup decision

---

## 2. Authentication Screens

### Login Screen

- Email / Password fields  
- **Forgot Password** link  
- **Sign Up** button for new users  
- Social login options (Google / Facebook via Firebase)  
- Validation error display area  

### Sign Up Screen

- Email, Password, Confirm Password fields  
- Terms of Service acceptance checkbox  
- **Already have an account?** link  
- Password strength indicator  

---

## 3. Account Creation Flow

### Profile Setup

- Full name input  
- Location preferences (for initial weather data)  
- Notification preferences  
- Profile picture upload *(optional)*  

---

## 4. Onboarding / Tutorial Screens

**Content (3–4 screens maximum):**
- **Welcome:** App purpose and value proposition  
- **Core Features:** How to check weather, save locations  
- **Customization:** Personalization options available  
- **Get Started:** Final call-to-action  

**Design Elements:**
- Progress indicators (dots or percentage)  
- **Skip** option for returning users  
- Visual illustrations or animations  
- Clear next / back navigation  

---

## 5. Homepage / Main Dashboard

### Navigation Elements

- **Bottom Navigation Bar** (FlutterFlow standard):
  - Home *(selected)*
  - Locations
  - Alerts
  - Profile



- **Drawer Menu**  
  Additional settings and options

---

# Key User Interactions

## Golden Path (Primary User Flow)

1. **Launch** → Splash screen (2s)  
2. **Authentication** → Login with existing credentials  
3. **Homepage Load** → Automatic weather fetch for default/saved location  
4. **Weather Interaction** → Scroll hourly forecast, tap day for details  
5. **Location Management** → Add new location via search  
6. **Personalization** → Change temperature units (°F / °C) in settings
