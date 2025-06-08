## ✨ Example Two: ScrollReveal Animations
#### 📄 Code
```
const sr = ScrollReveal({
  origin: 'top',
  distance: '60px',
  duration: 2500,
  delay: 300
  // reset: true
});

sr.reveal('.FindTheBest', {delay: 700, distance: '100px', origin: 'left'});
sr.reveal('.background-image', {delay: 700, distance: '100px', origin: 'right'});
sr.reveal('.background-up', {delay: 700, distance: '100px', origin: 'left'});
sr.reveal('.Title-NewArrived', {delay: 700, distance: '100px', origin: 'right'});
sr.reveal('.background-look', {delay: 700, distance: '100px', origin: 'right'});
sr.reveal('.Relaxed', {delay: 700, distance: '100px', origin: 'left'});
sr.reveal('.home__ingredient', {delay: 2000, interval: 100});
sr.reveal('.about__data, .recipe__list, .contact__data', {origin: 'right'});
sr.reveal('.about__img, .recipe__img, .contact__image', {origin: 'left'});
```
## 💡 Explanation

   -  ScrollReveal lets you animate elements as they enter the viewport.

   - .reveal() applies animation styles (slide, fade, etc) to specific CSS selectors.

   - You can customize the animation using delay, distance, and origin.


![- visual selection(6)](https://github.com/user-attachments/assets/a3766661-c6e5-4266-b67d-65278c138019)



