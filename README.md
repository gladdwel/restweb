# Ex.07 Restaurant Website
## Date : 03-12-2026
## REF NO : 26013221

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Tide & Ember – coastal seafood restaurant">
<title>Tide & Ember – Seafood Restaurant</title>
<style>
  :root {
    --deep: #0b3a42;
    --sea: #1c6c75;
    --glass: #e3f1ee;
    --amber: #f2a541;
    --white: #fbfdfc;
    --text: #172b2f;
  }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  html { scroll-behavior: smooth; }
  body { font-family: 'Trebuchet MS', Verdana, sans-serif; background: var(--white); color: var(--text); line-height: 1.65; }
  h1, h2, h3 { font-family: Georgia, 'Times New Roman', serif; }
  a:focus-visible, button:focus-visible, input:focus-visible, select:focus-visible { outline: 3px solid var(--amber); outline-offset: 2px; }

  /* Top bar */
  .topbar { background: var(--deep); display: flex; justify-content: space-between; align-items: center; padding: 14px 6vw; position: sticky; top: 0; z-index: 50; }
  .logo { font-family: Georgia, serif; font-size: 1.5rem; color: var(--amber); text-decoration: none; }
  .links { display: flex; gap: 26px; list-style: none; }
  .links a { color: var(--white); text-decoration: none; padding: 4px 0; border-bottom: 2px solid transparent; }
  .links a:hover { border-bottom-color: var(--amber); }
  .menu-btn { display: none; background: none; border: 2px solid var(--amber); color: var(--amber); padding: 4px 12px; border-radius: 6px; font-size: 1rem; cursor: pointer; }

  /* Hero */
  .hero { background: linear-gradient(160deg, var(--deep) 0%, var(--sea) 100%); color: var(--white); padding: 12vh 6vw; display: grid; grid-template-columns: 1.3fr 1fr; gap: 40px; align-items: center; }
  .hero h1 { font-size: clamp(2.4rem, 5vw, 4rem); line-height: 1.1; margin-bottom: 18px; }
  .hero p { max-width: 48ch; margin-bottom: 26px; font-size: 1.1rem; }
  .btn { display: inline-block; background: var(--amber); color: var(--deep); font-weight: bold; padding: 12px 28px; border-radius: 6px; text-decoration: none; border: none; cursor: pointer; font-size: 1rem; }
  .btn:hover { background: #ffc069; }
  .special { background: rgba(255,255,255,0.1); border: 2px dashed var(--amber); border-radius: 12px; padding: 26px; text-align: center; }
  .special .big { font-size: 3rem; }
  .special h2 { color: var(--amber); font-size: 1.4rem; }

  /* Shared */
  section { padding: 80px 6vw; scroll-margin-top: 60px; }
  .head { max-width: 640px; margin-bottom: 34px; }
  .head h2 { font-size: 2.2rem; color: var(--deep); }
  .head p { color: #4b6266; }

  /* Info strip */
  .info { background: var(--glass); display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 30px; }
  .info div { border-top: 4px solid var(--sea); padding-top: 12px; }
  .info h3 { color: var(--deep); font-size: 1.15rem; }

  /* Menu: tabs + list rows */
  .tabs { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 26px; border-bottom: 2px solid var(--glass); }
  .tabs button { background: none; border: none; padding: 10px 22px; font-size: 1rem; cursor: pointer; color: var(--sea); border-bottom: 4px solid transparent; margin-bottom: -2px; }
  .tabs button[aria-selected="true"] { color: var(--deep); font-weight: bold; border-bottom-color: var(--amber); }
  .panel { display: none; }
  .panel.show { display: block; }
  .dish { display: flex; align-items: baseline; gap: 12px; padding: 14px 0; border-bottom: 1px solid #d4e3e0; max-width: 760px; }
  .dish h3 { font-size: 1.1rem; color: var(--deep); }
  .dish p { font-size: 0.9rem; color: #5a7074; }
  .dish .price { margin-left: auto; font-weight: bold; color: var(--sea); white-space: nowrap; }
  .tag { font-size: 0.75rem; background: var(--amber); color: var(--deep); padding: 1px 8px; border-radius: 20px; margin-left: 6px; }

  /* Chefs */
  .chefs { background: var(--deep); color: var(--white); display: grid; grid-template-columns: 1fr 1fr; gap: 50px; align-items: center; }
  .chefs h2 { color: var(--amber); font-size: 2.2rem; margin-bottom: 14px; }
  .team { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
  .team div { background: rgba(255,255,255,0.08); padding: 18px; border-radius: 10px; }
  .team strong { color: var(--amber); display: block; }

  /* Booking */
  .book { display: grid; grid-template-columns: 1fr 1.2fr; gap: 50px; }
  form { display: grid; gap: 14px; }
  label { font-weight: bold; font-size: 0.95rem; color: var(--deep); }
  input, select { width: 100%; padding: 10px 12px; margin-top: 4px; border: 2px solid #b9d2ce; border-radius: 8px; font: inherit; background: #fff; }
  .row { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
  #msg { min-height: 1.6em; font-weight: bold; color: var(--sea); }

  footer { background: var(--amber); color: var(--deep); text-align: center; padding: 22px 10px; }

  @media (max-width: 800px) {
    .menu-btn { display: block; }
    .links { display: none; flex-direction: column; gap: 0; position: absolute; top: 100%; left: 0; right: 0; background: var(--deep); padding: 10px 6vw 18px; }
    .links.open { display: flex; }
    .links a { display: block; padding: 10px 0; }
    .hero, .chefs, .book { grid-template-columns: 1fr; }
    section { padding: 56px 6vw; }
  }
  @media (prefers-reduced-motion: reduce) { html { scroll-behavior: auto; } }
</style>
</head>
<body>

<header class="topbar">
  <a class="logo" href="#top">Tide &amp; Ember</a>
  <button class="menu-btn" id="menuBtn" aria-expanded="false" aria-controls="links">Menu</button>
  <ul class="links" id="links">
    <li><a href="#info">Hours</a></li>
    <li><a href="#menu">Menu</a></li>
    <li><a href="#chefs">Our team</a></li>
    <li><a href="#book">Book a table</a></li>
  </ul>
</header>

<main id="top">
  <div class="hero">
    <div>
      <h1>Fresh from the boats, finished over fire.</h1>
      <p>A coastal kitchen serving the morning's catch grilled over coals, with spices from the Tamil coast.</p>
      <a class="btn" href="#book">Book a table</a>
    </div>
    <div class="special">
      <div class="big" aria-hidden="true">🦞</div>
      <h2>Today's catch</h2>
      <p>Grilled lobster with garlic butter, served with lemon rice.</p>
      <p><strong>₹1,450</strong></p>
    </div>
  </div>

  <section id="info" class="info">
    <div><h3>Lunch</h3><p>12:00 PM to 3:30 PM, daily</p></div>
    <div><h3>Dinner</h3><p>6:30 PM to 11:00 PM, daily</p></div>
    <div><h3>Weekend brunch</h3><p>Sat and Sun, 10:00 AM to 1:00 PM</p></div>
    <div><h3>Find us</h3><p>7, Beach Road, Chennai</p></div>
  </section>

  <section id="menu">
    <div class="head">
      <h2>Our menu</h2>
      <p>Choose a course. Vegetarian dishes are marked.</p>
    </div>
    <div class="tabs" role="tablist" id="tabs">
      <button role="tab" aria-selected="true" data-tab="starters">Starters</button>
      <button role="tab" aria-selected="false" data-tab="mains">Mains</button>
      <button role="tab" aria-selected="false" data-tab="desserts">Desserts</button>
      <button role="tab" aria-selected="false" data-tab="drinks">Drinks</button>
    </div>

    <div class="panel show" id="starters">
      <div class="dish"><div><h3>Pepper Calamari</h3><p>Crisp squid, curry leaf, black pepper</p></div><span class="price">₹320</span></div>
      <div class="dish"><div><h3>Crab Rasam Shot</h3><p>Tangy broth with sweet crab meat</p></div><span class="price">₹260</span></div>
      <div class="dish"><div><h3>Garlic Prawns</h3><p>Tiger prawns in chilli garlic oil</p></div><span class="price">₹420</span></div>
      <div class="dish"><div><h3>Raw Banana Fry <span class="tag">Veg</span></h3><p>Spiced gram flour crust, mint chutney</p></div><span class="price">₹210</span></div>
    </div>

    <div class="panel" id="mains">
      <div class="dish"><div><h3>Coal-Grilled Seer Fish</h3><p>Banana leaf, lime, coastal masala</p></div><span class="price">₹680</span></div>
      <div class="dish"><div><h3>Chettinad Prawn Curry</h3><p>Coconut, fennel, stone-ground spices</p></div><span class="price">₹590</span></div>
      <div class="dish"><div><h3>Crab Masala</h3><p>Whole crab, onion tomato masala</p></div><span class="price">₹850</span></div>
      <div class="dish"><div><h3>Grilled Lobster</h3><p>Garlic butter, lemon rice</p></div><span class="price">₹1,450</span></div>
      <div class="dish"><div><h3>Mushroom Pepper Roast <span class="tag">Veg</span></h3><p>Wok-fired with crushed pepper, ghee rice</p></div><span class="price">₹380</span></div>
    </div>

    <div class="panel" id="desserts">
      <div class="dish"><div><h3>Tender Coconut Panna Cotta <span class="tag">Veg</span></h3><p>Palm jaggery syrup</p></div><span class="price">₹240</span></div>
      <div class="dish"><div><h3>Warm Chocolate Pot <span class="tag">Veg</span></h3><p>Sea salt and vanilla ice cream</p></div><span class="price">₹280</span></div>
      <div class="dish"><div><h3>Mango Kulfi <span class="tag">Veg</span></h3><p>Slow-frozen, cardamom</p></div><span class="price">₹190</span></div>
    </div>

    <div class="panel" id="drinks">
      <div class="dish"><div><h3>Fresh Lime Soda</h3><p>Sweet, salted or mixed</p></div><span class="price">₹90</span></div>
      <div class="dish"><div><h3>Tender Coconut</h3><p>Served chilled</p></div><span class="price">₹110</span></div>
      <div class="dish"><div><h3>Ginger Lemon Cooler</h3><p>Crushed ice, mint</p></div><span class="price">₹130</span></div>
      <div class="dish"><div><h3>Filter Coffee</h3><p>Brass tumbler</p></div><span class="price">₹60</span></div>
    </div>
  </section>

  <section id="chefs" class="chefs">
    <div>
      <h2>Cooked by people who grew up on this coast</h2>
      <p>Our kitchen buys directly from the Kasimedu fish market each morning, so the menu changes with the catch. If a fish is not fresh, it does not make it to your table.</p>
    </div>
    <div class="team">
      <div><strong>Ravi Kumar</strong>Head chef</div>
      <div><strong>Shalini Iyer</strong>Sous chef</div>
      <div><strong>Mohammed Imran</strong>Grill master</div>
      <div><strong>Deepa Nair</strong>Restaurant manager</div>
    </div>
  </section>

  <section id="book" class="book">
    <div class="head">
      <h2>Book a table</h2>
      <p>Tell us when you are coming and we will hold your table.</p>
      <p style="margin-top:18px"><strong>Address:</strong> 7, Beach Road, Chennai<br>
      <strong>Phone:</strong> <a href="tel:+910000000000">+91 00000 00000</a><br>
      <strong>Email:</strong> <a href="mailto:hello@example.com">hello@example.com</a></p>
    </div>
    <form id="bookForm" novalidate>
      <div><label for="name">Your name</label><input id="name" required></div>
      <div class="row">
        <div><label for="date">Date</label><input id="date" type="date" required></div>
        <div><label for="time">Time</label>
          <select id="time" required>
            <option value="">Choose</option>
            <option>12:30 PM</option><option>1:30 PM</option><option>7:00 PM</option>
            <option>8:00 PM</option><option>9:00 PM</option>
          </select></div>
      </div>
      <div><label for="guests">Number of guests</label><input id="guests" type="number" min="1" max="12" value="2" required></div>
      <button class="btn" type="submit">Reserve table</button>
      <p id="msg" role="status"></p>
    </form>
  </section>
</main>

<footer>
  <p>&copy; 2026 Tide &amp; Ember. Made by YOUR NAME HERE.</p>
</footer>

<script>
  // Mobile menu
  var btn = document.getElementById('menuBtn');
  var links = document.getElementById('links');
  btn.addEventListener('click', function () {
    var open = links.classList.toggle('open');
    btn.setAttribute('aria-expanded', open);
  });
  links.addEventListener('click', function () { links.classList.remove('open'); });

  // Menu tabs
  var tabs = document.querySelectorAll('#tabs button');
  var panels = document.querySelectorAll('.panel');
  tabs.forEach(function (t) {
    t.addEventListener('click', function () {
      tabs.forEach(function (x) { x.setAttribute('aria-selected', 'false'); });
      t.setAttribute('aria-selected', 'true');
      panels.forEach(function (p) { p.classList.toggle('show', p.id === t.dataset.tab); });
    });
  });

  // Booking form
  var form = document.getElementById('bookForm');
  var msg = document.getElementById('msg');
  document.getElementById('date').min = new Date().toISOString().split('T')[0];
  form.addEventListener('submit', function (e) {
    e.preventDefault();
    var name = document.getElementById('name').value.trim();
    var date = document.getElementById('date').value;
    var time = document.getElementById('time').value;
    var guests = document.getElementById('guests').value;
    if (!name || !date || !time || !guests) {
      msg.textContent = 'Please fill in your name, date, time and number of guests.';
      return;
    }
    msg.textContent = 'Thanks, ' + name + '. Table for ' + guests + ' booked on ' + date + ' at ' + time + '.';
    form.reset();
  });
</script>
</body>
</html>
```


## OUTPUT:
![alt text](<Screenshot 2026-12-03 102703.png>)

![alt text](<Screenshot 2026-12-03 102726.png>)

![alt text](<Screenshot 2026-12-03 102742.png>) 

![alt text](<Screenshot 2026-12-03 102638.png>)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
