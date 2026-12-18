// Prohori Labs: small page helpers (menu, year, Caesar demo).
{
  const menu = document.getElementById('menu');
  const nav = document.getElementById('nav');
  menu.addEventListener('click', () => {
    const open = nav.classList.toggle('open');
    menu.setAttribute('aria-expanded', String(open));
  });
  nav.addEventListener('click', e => {
    if (e.target.tagName === 'A') { nav.classList.remove('open'); menu.setAttribute('aria-expanded', 'false'); }
  });

  document.getElementById('year').textContent = new Date().getFullYear();

  const plain = document.getElementById('plain');
  const shift = document.getElementById('shift');
  const shiftv = document.getElementById('shiftv');
  const cipher = document.getElementById('cipher');
  const caesar = (text, k) => text.replace(/[a-z]/gi, ch => {
    const base = ch <= 'Z' ? 65 : 97;
    return String.fromCharCode((ch.charCodeAt(0) - base + k) % 26 + base);
  });
  const update = () => {
    const k = Number(shift.value);
    shiftv.textContent = k;
    cipher.textContent = caesar(plain.value, k) || ' ';
  };
  plain.addEventListener('input', update);
  shift.addEventListener('input', update);
  update();
}
