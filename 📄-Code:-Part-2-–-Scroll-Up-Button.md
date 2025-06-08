#### 📄 Code: Part 2 – Scroll Up Button
```
const scrollUp = () => {
  const scrollUp = document.getElementById('scroll-up');
  this.scrollY >= 360
    ? scrollUp.classList.add('show-scroll')
    : scrollUp.classList.remove('show-scroll');
}

window.addEventListener('scroll', scrollUp);
```
## 💡 Explanation

   -  When user scrolls more than 360px down, the element with id scroll-up gets show-scroll class (e.g. a scroll-to-top button appears).

    - Removes the class if scrolled above 360px.

    - scrollUp runs every time the user scrolls using window.addEventListener('scroll', scrollUp).


