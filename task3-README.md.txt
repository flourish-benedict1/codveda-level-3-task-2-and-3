# Level 3 Task 3 - Advanced Animations
By: Flourish Benedict
Library: GSAP + ScrollTrigger

## Animations I Made
1. Hero Timeline - image, title, subtitle, buttons animate one after another on load
2. ScrollTrigger - About text slides in on scroll
3. Skills bars - fill from 0% to 90%, 75%, 85%, 70% when scrolled to
4. Project cards - stagger up one by one on scroll
5. Hover effects - cards lift + scale, buttons scale

## Accessibility
- Added prefers-reduced-motion: reduce - stops animations for users who don't want motion
- Kept all animations with transform + opacity only (fast, no layout shift)

## Performance
- Used GSAP from CDN, transform/opacity only for 60fps
- Kept lazy loading from Task 2