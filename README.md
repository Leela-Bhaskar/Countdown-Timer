Animated Vue.js Countdown Timer
A simple, reusable, and beautifully animated countdown timer component built with Vue.js 3 and styled with Tailwind CSS. This project was created as a frontend practice to demonstrate the power and simplicity of Vue's Composition API for creating reactive user interfaces.

Features
Reusable Component: The countdown-timer is a self-contained component that can be easily integrated into any Vue project.

Dynamic & Reactive: The timer updates in real-time every second.

Engaging Animations: Subtle "tick" animations provide visual feedback whenever a number changes, enhancing the user experience.

Customizable Target Date: Easily set any future date and time for the countdown.

Modern Styling: Styled with Tailwind CSS for a clean, responsive, and modern look that includes a dark mode.

Efficient: Uses Vue's Composition API for clean and performant logic, including proper cleanup of intervals to prevent memory leaks.

How to Use
This project is contained within a single index.html file and requires no build step.

Clone the repository or download the index.html file.

Open the index.html file in your web browser.

That's it! The countdown timer will start immediately.

Customization
To change the countdown's target date, simply open the index.html file and modify the targetDate value within the main Vue app instance:

// ... inside the <script> tag

const app = createApp({
    setup() {
        // Change this value to your desired future date and time
        const targetDate = ref('2026-01-01T00:00:00'); 
        
        return {
            targetDate
        };
    }
});

// ...

Technologies Used
Vue.js 3: The progressive JavaScript framework used for building the user interface.

Tailwind CSS: A utility-first CSS framework for rapid UI development.

HTML5 & CSS3: For the core structure and custom animations.

Key Concepts Demonstrated
This project serves as a practical example of several key Vue 3 Composition API features:

ref(): To create reactive state for the current time and animation triggers.

computed(): To efficiently calculate the remaining days, hours, minutes, and seconds. This property automatically re-evaluates whenever its dependencies change.

watch(): To observe changes in the timeRemaining computed property and trigger animations accordingly.

onMounted & onUnmounted: Lifecycle hooks used to safely set up and tear down the setInterval timer, preventing performance issues.

Props: To pass the targetDate from the parent application into the reusable countdown-timer component.
