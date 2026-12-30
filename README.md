# always-open-ai-by-mel
const menuButton = document.querySelector('.menu-toggle');
const nav = document.querySelector('.nav');
menuButton?.addEventListener('click', () => {
  const isOpen = nav.classList.toggle('open');
  menuButton.setAttribute('aria-expanded', String(isOpen));
});
nav?.querySelectorAll('a').forEach(link => link.addEventListener('click', () => {
  nav.classList.remove('open');
  menuButton?.setAttribute('aria-expanded', 'false');
}));
document.getElementById('year').textContent = new Date().getFullYear();

const form = document.getElementById('lead-form');
const status = document.getElementById('form-status');
form?.addEventListener('submit', event => {
  event.preventDefault();
  const data = new FormData(form);
  const subject = encodeURIComponent(`Free demo inquiry — ${data.get('business') || data.get('name')}`);
  const body = encodeURIComponent(
`Hello Always Open AI by Mel,

I'd like to learn more about a free demonstration.

Name: ${data.get('name')}
Business: ${data.get('business') || 'Not provided'}
Email: ${data.get('email')}
Interested in: ${data.get('need')}
Additional details: ${data.get('message') || 'None'}

Please contact me about next steps.`
  );
  status.textContent = 'Your email app should open with your inquiry ready. Review it and press Send to contact us.';
  window.location.href = `mailto:Rcrownbymd@yahoo.com?subject=${subject}&body=${body}`;
});
document.querySelectorAll('[data-plan]').forEach(link => {
  link.addEventListener('click', () => {
    const select = document.getElementById('need');
    if (select) select.value = 'Not sure yet — let\\'s talk';
  });
});
