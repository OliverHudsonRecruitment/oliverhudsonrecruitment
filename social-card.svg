
const menuButton = document.querySelector('.menu-toggle');
const nav = document.querySelector('.site-nav');
if (menuButton && nav) {
  menuButton.addEventListener('click', () => {
    const open = nav.classList.toggle('open');
    menuButton.setAttribute('aria-expanded', String(open));
  });
}
document.querySelectorAll('.site-nav a').forEach(a => a.addEventListener('click', () => {
  nav?.classList.remove('open');
  menuButton?.setAttribute('aria-expanded','false');
}));
document.getElementById('year').textContent = new Date().getFullYear();

const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      observer.unobserve(entry.target);
    }
  });
}, {threshold: .12});
document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

document.querySelectorAll('form[data-mailto]').forEach(form => {
  form.addEventListener('submit', event => {
    event.preventDefault();
    if (!form.reportValidity()) return;
    const data = new FormData(form);
    const lines = [];
    for (const [key, value] of data.entries()) {
      if (String(value).trim()) lines.push(`${key}: ${value}`);
    }
    const subject = `${form.dataset.formType} - ${data.get('Name') || 'Website Inquiry'}`;
    const body = `Hello OliverHudson Recruitment,\n\n${lines.join('\n')}\n\nThank you.`;
    window.location.href = `mailto:${form.dataset.mailto}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`;
  });
});

const banner = document.getElementById('cookieBanner');
const consent = localStorage.getItem('oh-cookie-choice');
if (banner && !consent) banner.hidden = false;
document.querySelectorAll('[data-cookie]').forEach(button => {
  button.addEventListener('click', () => {
    localStorage.setItem('oh-cookie-choice', button.dataset.cookie);
    if (banner) banner.hidden = true;
    if (button.dataset.cookie === 'decline') {
      window['ga-disable-G-6CMFX0GDWJ'] = true;
    }
  });
});
if (consent === 'decline') window['ga-disable-G-6CMFX0GDWJ'] = true;
