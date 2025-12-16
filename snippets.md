## Create sticky nav - CSS solution not supported by Hubspot's page structure

```
document.addEventListener("DOMContentLoaded", function () {

  // Create sticky nav - CSS solution not supported by Hubspot's page structure
  const subnav = document.getElementById('subnav');
  const subnavOffset = subnav.getBoundingClientRect().top + window.scrollY - 131;
  const containerFluid = subnav.closest('.container-fluid');

  window.addEventListener('scroll', () => {
    if (window.scrollY >= subnavOffset) {
      subnav.classList.add('fixed');
      if (containerFluid) {
        containerFluid.classList.add('scrolled');
      }
    } else {
      subnav.classList.remove('fixed');
      if (containerFluid) {
        containerFluid.classList.remove('scrolled');
      }
    }
  });

  // Offset anchor link to appear below the fixed header - CSS solution not supported by Hubspot's page structure
  const OFFSET = 195;

  function scrollToAnchor(anchorId, smooth = true) {
    const el = document.getElementById(anchorId);
    if (!el) return;

    const y = el.getBoundingClientRect().top + window.pageYOffset - OFFSET;
    window.scrollTo({ top: y, behavior: smooth ? 'smooth' : 'auto' });
  }

  document.querySelectorAll('a[href^="#"]').forEach(anchor => {
    anchor.addEventListener("click", function (e) {
      const anchorId = this.getAttribute("href").slice(1);
      const target = document.getElementById(anchorId);
      if (target) {
        e.preventDefault();
        scrollToAnchor(anchorId);
        history.pushState(null, "", `#${anchorId}`);
      }
    });
  });

  if (window.location.hash) {
    const anchorId = window.location.hash.substring(1);
    setTimeout(() => {
      scrollToAnchor(anchorId, false);
    }, 200);
  }

  // Update menu state on page scroll
  const OFFSET_DOWN = 195;
  const links = document.querySelectorAll('#subnav a');
  const sections = Array.from(links).map(link => {
    const id = link.getAttribute('href').slice(1);
    return document.getElementById(id);
  });

  let lastScrollY = window.pageYOffset;

  function setActive(id) {
    links.forEach(link => {
      const li = link.closest('li');
      if (li) {
        li.classList.toggle('active', link.getAttribute('href') === `#${id}`);
      }
    });
  }

  const downObserver = new IntersectionObserver((entries) => {
    if (window.pageYOffset <= lastScrollY) return;
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        setActive(entry.target.id);
      }
    });
    lastScrollY = window.pageYOffset;
  }, {
    root: null,
    rootMargin: `-${OFFSET_DOWN}px 0px -${window.innerHeight - OFFSET_DOWN - 1}px 0px`,
    threshold: 0
  });

  const upObserver = new IntersectionObserver((entries) => {
    if (window.pageYOffset >= lastScrollY) return;
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        setActive(entry.target.id);
      }
    });
    lastScrollY = window.pageYOffset;
  }, {
    root: null,
    rootMargin: '-50% 0px -50% 0px',
    threshold: 0
  });

  sections.forEach(section => {
    if (section) {
      downObserver.observe(section);
      upObserver.observe(section);
    }
  });

});
```
