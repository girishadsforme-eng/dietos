// ============================================================
// DietOS — Complete Application Logic
// ============================================================

const PASSWORD = 'Girish';
let currentModule = 'dashboard';

// -------- DATE HELPERS --------
const toKey = d => d.toISOString().split('T')[0];
const today = () => toKey(new Date());
const parseDate = s => new Date(s + 'T00:00:00');
const fmt = d => parseDate(d).toLocaleDateString('en-IN', { day:'2-digit', month:'short', year:'numeric' });
const dayNames = ['Sun','Mon','Tue','Wed','Thu','Fri','Sat'];
const monthNames = ['January','February','March','April','May','June','July','August','September','October','November','December'];

// -------- STORAGE HELPERS --------
const get = k => { try { return JSON.parse(localStorage.getItem('dos_' + k)); } catch(e){ return null; } };
const set = (k,v) => localStorage.setItem('dos_' + k, JSON.stringify(v));
const del = k => localStorage.removeItem('dos_' + k);

// -------- LOGIN --------
function attemptLogin() {
  const v = document.getElementById('passwordInput').value;
  if (v === PASSWORD) {
    document.getElementById('loginScreen').classList.add('hidden');
    document.getElementById('app').classList.remove('hidden');
    initApp();
  } else {
    document.getElementById('loginError').textContent = 'Incorrect password. Try again.';
    document.getElementById('passwordInput').value = '';
  }
}
document.getElementById('passwordInput').addEventListener('keydown', e => { if(e.key==='Enter') attemptLogin(); });

function logout() {
  document.getElementById('app').classList.add('hidden');
  document.getElementById('loginScreen').classList.remove('hidden');
  document.getElementById('passwordInput').value = '';
}

// -------- INIT --------
function initApp() {
  document.getElementById('todayDate').textContent = new Date().toLocaleDateString('en-IN', { weekday:'long', day:'numeric', month:'long', year:'numeric' });
  initDietDates();
  initWaterDates();
  initSuppDates();
  initGymDates();
  initCardioDates();
  initSleepDates();
  initMoodDates();
  initCalendar();
  populateBPCheckboxes();
  setDefaultDates();
  renderDashboard();
}

function setDefaultDates() {
  const t = today();
  ['journalDate','photoDate','prDate','we-date'].forEach(id => {
    const el = document.getElementById(id);
    if(el) el.value = t;
  });
}

// -------- NAVIGATION --------
function showModule(name) {
  document.querySelectorAll('.module').forEach(m => m.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
  const mod = document.getElementById('module-' + name);
  if(mod) mod.classList.add('active');
  currentModule = name;
  document.querySelectorAll('.nav-item').forEach(n => {
    if(n.getAttribute('onclick') && n.getAttribute('onclick').includes("'" + name + "'")) n.classList.add('active');
  });
  document.getElementById('topbarTitle').textContent = {
    dashboard:'Dashboard', calendar:'Calendar', diet:'Diet Tracker',
    calories:'Calories & Macros', water:'Water Tracker', supplements:'Supplements',
    gym:'Gym Tracker', cardio:'Cardio Tracker', pr:'PR Tracker',
    bodyparts:'Body Part Tracker', weight:'Weight & Body', sleep:'Sleep Tracker',
    mood:'Mood & Energy', photos:'Progress Photos', journal:'Fitness Journal',
    analytics:'Analytics', streaks:'Streaks', achievements:'Achievements', backup:'Backup & Restore'
  }[name] || name;
  // Render relevant module
  const renders = {
    dashboard: renderDashboard, diet: renderDiet, water: renderWater,
    supplements: renderSupplements, gym: renderGym, cardio: renderCardio,
    pr: renderPRs, bodyparts: renderBodyParts, weight: renderWeight,
    sleep: renderSleep, mood: renderMood, photos: renderPhotos,
    journal: renderJournalEntries, analytics: renderAnalytics,
    streaks: renderStreaks, achievements: renderAchievements, backup: renderBackup,
    calories: renderCalories, calendar: renderCalendar
  };
  if(renders[name]) renders[name]();
  if(window.innerWidth < 768) document.getElementById('sidebar').classList.remove('open');
}

function toggleSidebar() {
  document.getElementById('sidebar').classList.toggle('open');
}

// ============================================================
// MEAL / DIET DATA
// ============================================================
const MEALS_TEMPLATE = [
  { id:'m1', name:'Meal 1 — Breakfast', items:[
    { id:'m1i1', name:'Oats 80g', cal:304, prot:11, carb:54, fat:6 },
    { id:'m1i2', name:'Milk 300ml', cal:186, prot:10, carb:14, fat:10 },
    { id:'m1i3', name:'Whey Protein 1 Scoop', cal:120, prot:25, carb:3, fat:2 },
    { id:'m1i4', name:'Banana', cal:89, prot:1, carb:23, fat:0 },
    { id:'m1i5', name:'Peanut Butter 1 Tbsp', cal:94, prot:4, carb:3, fat:8 },
  ]},
  { id:'m2', name:'Meal 2 — Lunch', items:[
    { id:'m2i1', name:'Multigrain Roti × 2', cal:200, prot:8, carb:38, fat:4 },
    { id:'m2i2', name:'Paneer 150g', cal:402, prot:21, carb:5, fat:33 },
    { id:'m2i3', name:'Dal 1 Bowl', cal:150, prot:9, carb:25, fat:3 },
    { id:'m2i4', name:'Salad', cal:30, prot:2, carb:6, fat:0 },
    { id:'m2i5', name:'Curd 1 Bowl', cal:100, prot:8, carb:10, fat:3 },
  ]},
  { id:'m3', name:'Meal 3 — Evening Snack', items:[
    { id:'m3i1', name:'Brown Bread 2 Slices', cal:160, prot:6, carb:30, fat:2 },
    { id:'m3i2', name:'Peanut Butter 1 Tbsp', cal:94, prot:4, carb:3, fat:8 },
    { id:'m3i3', name:'Apple or Banana', cal:80, prot:0, carb:21, fat:0 },
    { id:'m3i4', name:'Black Coffee', cal:5, prot:0, carb:0, fat:0 },
  ]},
  { id:'m4', name:'Meal 4 — Post-Workout', items:[
    { id:'m4i1', name:'Whey Protein 1 Scoop', cal:120, prot:25, carb:3, fat:2 },
    { id:'m4i2', name:'White Rice 100g', cal:130, prot:3, carb:28, fat:0 },
    { id:'m4i3', name:'Sprouts 50g', cal:52, prot:4, carb:8, fat:1 },
  ]},
  { id:'m5', name:'Meal 5 — Dinner', items:[
    { id:'m5i1', name:'Roti × 2', cal:200, prot:6, carb:40, fat:2 },
    { id:'m5i2', name:'Soya Chunks 100g OR Paneer 150g', cal:350, prot:40, carb:20, fat:8 },
  ]},
];

const NUTRITION_TARGETS = { cal: 2400, prot: 177, carb: 240, fat: 62 };

let dietDate = today();

function initDietDates() { dietDate = today(); renderDiet(); }

function dietPrevDay() { dietDate = toKey(new Date(parseDate(dietDate).setDate(parseDate(dietDate).getDate()-1))); renderDiet(); }
function dietNextDay() { dietDate = toKey(new Date(parseDate(dietDate).setDate(parseDate(dietDate).getDate()+1))); renderDiet(); }
function dietToday() { dietDate = today(); renderDiet(); }

function getDietData(date) {
  return get('diet_' + date) || { checked: {}, mealChecked: {} };
}
function saveDietData(date, data) { set('diet_' + date, data); }

function renderDiet() {
  document.getElementById('dietDate').textContent = fmt(dietDate);
  const data = getDietData(dietDate);
  const html = MEALS_TEMPLATE.map(meal => {
    const totalItems = meal.items.length;
    const checkedItems = meal.items.filter(it => data.checked[it.id]).length;
    const mealPct = Math.round((checkedItems / totalItems) * 100);
    const mealDone = data.mealChecked[meal.id] || false;
    return `<div class="meal-card">
      <div class="meal-header" onclick="toggleMealCollapse('${meal.id}')">
        <span class="meal-name">${meal.name}</span>
        <span class="meal-pct">${mealPct}%</span>
        <button class="meal-complete-btn ${mealDone?'done':''}" onclick="toggleMealComplete('${meal.id}', event)">✓</button>
      </div>
      <div class="meal-items" id="meal-items-${meal.id}">
        ${meal.items.map(item => `
          <div class="food-item">
            <input type="checkbox" class="food-cb" ${data.checked[item.id]?'checked':''} onchange="toggleFood('${item.id}', '${meal.id}', this.checked)" />
            <span class="food-name ${data.checked[item.id]?'done':''}">${item.name}</span>
            <span class="food-macros">${item.cal}cal · ${item.prot}P · ${item.carb}C · ${item.fat}F</span>
          </div>
        `).join('')}
      </div>
    </div>`;
  }).join('');
  document.getElementById('mealsList').innerHTML = html;
  updateDietSummary();
}

function toggleFood(itemId, mealId, checked) {
  const data = getDietData(dietDate);
  data.checked[itemId] = checked;
  saveDietData(dietDate, data);
  updateDietSummary();
  updateStreaks();
  updateDailyScore();
  renderDashboard();
}

function toggleMealComplete(mealId, e) {
  e.stopPropagation();
  const data = getDietData(dietDate);
  const meal = MEALS_TEMPLATE.find(m => m.id === mealId);
  if(meal) {
    const allChecked = meal.items.every(it => data.checked[it.id]);
    meal.items.forEach(it => { data.checked[it.id] = !allChecked; });
    data.mealChecked[mealId] = !allChecked;
  }
  saveDietData(dietDate, data);
  renderDiet();
  updateStreaks();
  updateDailyScore();
  renderDashboard();
}

function toggleMealCollapse(mealId) {
  const el = document.getElementById('meal-items-' + mealId);
  if(el) el.style.display = el.style.display === 'none' ? '' : 'none';
}

function updateDietSummary() {
  const data = getDietData(dietDate);
  let cal=0, prot=0, carb=0, fat=0, totalItems=0, checkedItems=0;
  MEALS_TEMPLATE.forEach(meal => meal.items.forEach(item => {
    totalItems++;
    if(data.checked[item.id]) {
      cal += item.cal; prot += item.prot; carb += item.carb; fat += item.fat; checkedItems++;
    }
  }));
  const pct = totalItems ? Math.round((checkedItems/totalItems)*100) : 0;
  document.getElementById('dc-cal').textContent = cal;
  document.getElementById('dc-prot').textContent = prot + 'g';
  document.getElementById('dc-carb').textContent = carb + 'g';
  document.getElementById('dc-fat').textContent = fat + 'g';
  document.getElementById('dc-pct').textContent = pct + '%';
  setBar('mbar-cal', (cal/NUTRITION_TARGETS.cal)*100);
  setBar('mbar-prot', (prot/NUTRITION_TARGETS.prot)*100);
  setBar('mbar-carb', (carb/NUTRITION_TARGETS.carb)*100);
  setBar('mbar-fat', (fat/NUTRITION_TARGETS.fat)*100);
  // Scores
  document.getElementById('dsc-today').textContent = pct + '%';
  document.getElementById('dsc-week').textContent = getWeekDietScore() + '%';
  document.getElementById('dsc-month').textContent = getMonthDietScore() + '%';
}

function setBar(id, pct) {
  const el = document.getElementById(id);
  if(el) el.style.width = Math.min(100, pct) + '%';
}

function getDietCompletion(date) {
  const data = getDietData(date);
  let total=0, checked=0;
  MEALS_TEMPLATE.forEach(m => m.items.forEach(it => { total++; if(data.checked[it.id]) checked++; }));
  return total ? Math.round((checked/total)*100) : 0;
}

function getWeekDietScore() {
  const d = parseDate(today());
  let sum=0, count=0;
  for(let i=6;i>=0;i--) {
    const dd = new Date(d); dd.setDate(d.getDate()-i);
    sum += getDietCompletion(toKey(dd)); count++;
  }
  return Math.round(sum/count);
}

function getMonthDietScore() {
  const d = new Date();
  const y = d.getFullYear(), m = d.getMonth();
  const days = new Date(y, m+1, 0).getDate();
  let sum=0, count=0;
  for(let i=1;i<=days;i++) {
    const dd = toKey(new Date(y, m, i));
    const c = getDietCompletion(dd);
    if(c > 0) { sum += c; count++; }
  }
  return count ? Math.round(sum/count) : 0;
}

// ============================================================
// CALORIES MODULE
// ============================================================
function renderCalories() {
  const weeks = [];
  const d = new Date();
  for(let i=6;i>=0;i--) {
    const dd = new Date(d); dd.setDate(d.getDate()-i);
    const k = toKey(dd);
    const data = getDietData(k);
    let cal=0,prot=0,carb=0,fat=0;
    MEALS_TEMPLATE.forEach(m => m.items.forEach(it => {
      if(data.checked[it.id]) { cal+=it.cal; prot+=it.prot; carb+=it.carb; fat+=it.fat; }
    }));
    weeks.push({ date:k, cal, prot, carb, fat });
  }
  const html = weeks.map(w => `
    <div class="weight-entry-row">
      <span class="we-date-lbl">${fmt(w.date)}</span>
      <span class="we-val">${w.cal} kcal</span>
      <span class="we-val">${w.prot}g P</span>
      <span class="we-val">${w.carb}g C</span>
      <span class="we-val">${w.fat}g F</span>
    </div>
  `).join('') || '<div class="empty-state"><span class="empty-icon">🔥</span>No data yet</div>';
  document.getElementById('calWeekHistory').innerHTML = html;
  renderCustomFoodList();
}

function addCustomFood() {
  const name = document.getElementById('cf-name').value.trim();
  const cal = +document.getElementById('cf-cal').value;
  if(!name) { showToast('Enter food name'); return; }
  const foods = get('custom_foods') || [];
  foods.push({ id: Date.now(), name, cal, prot: +document.getElementById('cf-prot').value, carb: +document.getElementById('cf-carb').value, fat: +document.getElementById('cf-fat').value });
  set('custom_foods', foods);
  ['cf-name','cf-cal','cf-prot','cf-carb','cf-fat'].forEach(id => document.getElementById(id).value = '');
  renderCustomFoodList();
  showToast('Food saved!');
}

function renderCustomFoodList() {
  const foods = get('custom_foods') || [];
  if(!document.getElementById('customFoodList')) return;
  if(!foods.length) { document.getElementById('customFoodList').innerHTML = '<div class="empty-state"><span class="empty-icon">🍽️</span>No custom foods yet</div>'; return; }
  document.getElementById('customFoodList').innerHTML = foods.map(f => `
    <div class="weight-entry-row">
      <span style="flex:1">${f.name}</span>
      <span class="we-val">${f.cal}kcal</span>
      <span class="we-val">${f.prot}P</span>
      <span class="we-val">${f.carb}C</span>
      <span class="we-val">${f.fat}F</span>
      <button onclick="deleteCustomFood(${f.id})" style="background:none;border:none;color:var(--red);cursor:pointer">✕</button>
    </div>
  `).join('');
}

function deleteCustomFood(id) {
  let foods = get('custom_foods') || [];
  foods = foods.filter(f => f.id !== id);
  set('custom_foods', foods);
  renderCustomFoodList();
}

// ============================================================
// WATER TRACKER
// ============================================================
let waterDate = today();
function initWaterDates() { waterDate = today(); renderWater(); }
function waterPrevDay() { waterDate = toKey(new Date(parseDate(waterDate).setDate(parseDate(waterDate).getDate()-1))); renderWater(); }
function waterNextDay() { waterDate = toKey(new Date(parseDate(waterDate).setDate(parseDate(waterDate).getDate()+1))); renderWater(); }
function waterToday() { waterDate = today(); renderWater(); }

const WATER_GOAL = 4000;

function getWaterData(date) { return get('water_' + date) || { total: 0, log: [] }; }
function saveWaterData(date, data) { set('water_' + date, data); }

function addWater(ml) {
  const data = getWaterData(waterDate);
  data.total += ml;
  data.log.push({ time: new Date().toLocaleTimeString('en-IN', { hour:'2-digit', minute:'2-digit' }), ml });
  saveWaterData(waterDate, data);
  renderWater();
  updateStreaks();
  updateDailyScore();
  renderDashboard();
}

function addWaterCustom() {
  const v = +document.getElementById('waterCustom').value;
  if(v > 0) { addWater(v); document.getElementById('waterCustom').value = ''; }
}

function resetWater() {
  if(!confirm('Reset water for today?')) return;
  saveWaterData(waterDate, { total: 0, log: [] });
  renderWater();
  renderDashboard();
}

function renderWater() {
  document.getElementById('waterDate').textContent = fmt(waterDate);
  const data = getWaterData(waterDate);
  const pct = Math.min(100, Math.round((data.total / WATER_GOAL) * 100));
  document.getElementById('waterLevel').style.height = pct + '%';
  document.getElementById('waterAmount').textContent = data.total + ' ml';
  document.getElementById('waterGoalText').textContent = `${data.total} / ${WATER_GOAL} ml`;
  document.getElementById('waterPct').textContent = pct + '%';
  // Log
  const logHtml = data.log.slice().reverse().map(l => `<div style="display:flex;justify-content:space-between;padding:6px 0;border-bottom:1px solid var(--border);font-size:13px;"><span style="color:var(--blue)">+${l.ml}ml</span><span style="color:var(--text3)">${l.time}</span></div>`).join('');
  document.getElementById('waterLog').innerHTML = logHtml || '<div style="color:var(--text3);font-size:12px;padding:12px 0">No entries yet</div>';
  // Weekly history
  renderWaterWeekHistory();
}

function renderWaterWeekHistory() {
  const d = new Date();
  let html = '';
  for(let i=6;i>=0;i--) {
    const dd = new Date(d); dd.setDate(d.getDate()-i);
    const k = toKey(dd);
    const data = getWaterData(k);
    const pct = Math.min(100, Math.round((data.total / WATER_GOAL)*100));
    html += `<div class="week-day-row">
      <span class="wdr-day">${dayNames[dd.getDay()]}</span>
      <span class="wdr-score">${(data.total/1000).toFixed(1)}L</span>
      <div class="wdr-bar"><div class="wdr-fill" style="width:${pct}%;background:var(--blue)"></div></div>
      <span style="font-size:11px;color:var(--text3);min-width:32px">${pct}%</span>
    </div>`;
  }
  document.getElementById('waterWeekHistory').innerHTML = html;
}

// ============================================================
// SUPPLEMENTS
// ============================================================
const SUPPLEMENTS = [
  { id:'s1', name:'Creatine', dose:'3–5g', icon:'🧪' },
  { id:'s2', name:'Whey Protein (Scoop 1)', dose:'1 Scoop', icon:'🥛' },
  { id:'s3', name:'Whey Protein (Scoop 2)', dose:'1 Scoop', icon:'🥛' },
  { id:'s4', name:'Black Coffee', dose:'1 Cup', icon:'☕' },
];

let suppDate = today();
function initSuppDates() { suppDate = today(); renderSupplements(); }
function suppPrevDay() { suppDate = toKey(new Date(parseDate(suppDate).setDate(parseDate(suppDate).getDate()-1))); renderSupplements(); }
function suppNextDay() { suppDate = toKey(new Date(parseDate(suppDate).setDate(parseDate(suppDate).getDate()+1))); renderSupplements(); }
function suppToday() { suppDate = today(); renderSupplements(); }

function getSuppData(date) { return get('supp_' + date) || {}; }

function toggleSupp(id) {
  const data = getSuppData(suppDate);
  data[id] = !data[id];
  set('supp_' + suppDate, data);
  renderSupplements();
  updateStreaks();
  updateDailyScore();
  renderDashboard();
}

function getSuppCompletion(date) {
  const data = getSuppData(date);
  const done = SUPPLEMENTS.filter(s => data[s.id]).length;
  return Math.round((done / SUPPLEMENTS.length) * 100);
}

function renderSupplements() {
  document.getElementById('suppDate').textContent = fmt(suppDate);
  const data = getSuppData(suppDate);
  document.getElementById('suppList').innerHTML = SUPPLEMENTS.map(s => `
    <div class="supp-item ${data[s.id]?'done':''}" onclick="toggleSupp('${s.id}')">
      <input type="checkbox" class="supp-cb" ${data[s.id]?'checked':''} onclick="event.stopPropagation()" onchange="toggleSupp('${s.id}')" />
      <span class="supp-icon">${s.icon}</span>
      <span class="supp-name">${s.name}</span>
      <span class="supp-dose">${s.dose}</span>
    </div>
  `).join('');
  document.getElementById('supp-today-pct').textContent = getSuppCompletion(suppDate) + '%';
  // Week
  const d = new Date(); let wsum=0;
  for(let i=6;i>=0;i--) { const dd=new Date(d); dd.setDate(d.getDate()-i); wsum+=getSuppCompletion(toKey(dd)); }
  document.getElementById('supp-week-pct').textContent = Math.round(wsum/7) + '%';
  // Month
  const mn = new Date(); const days = new Date(mn.getFullYear(), mn.getMonth()+1, 0).getDate();
  let msum=0; for(let i=1;i<=days;i++) { msum+=getSuppCompletion(toKey(new Date(mn.getFullYear(), mn.getMonth(), i))); }
  document.getElementById('supp-month-pct').textContent = Math.round(msum/days) + '%';
  // History
  renderSuppHistory();
}

function renderSuppHistory() {
  const d = new Date();
  let html = '';
  for(let i=6;i>=0;i--) {
    const dd = new Date(d); dd.setDate(d.getDate()-i);
    const k = toKey(dd);
    const pct = getSuppCompletion(k);
    html += `<div class="week-day-row">
      <span class="wdr-day">${dayNames[dd.getDay()]}</span>
      <span class="wdr-score">${pct}%</span>
      <div class="wdr-bar"><div class="wdr-fill" style="width:${pct}%;background:var(--purple)"></div></div>
    </div>`;
  }
  document.getElementById('suppHistory').innerHTML = html;
}

// ============================================================
// GYM TRACKER
// ============================================================
const BODY_PARTS = ['Chest','Back','Shoulders','Biceps','Triceps','Forearms','Legs','Quads','Hamstrings','Calves','Abs','Core','Traps','Rear Delts'];
let gymDate = today();
let selectedBodyParts = [];
let exerciseEntries = [];

function initGymDates() { gymDate = today(); renderGym(); }
function gymPrevDay() { gymDate = toKey(new Date(parseDate(gymDate).setDate(parseDate(gymDate).getDate()-1))); renderGym(); }
function gymNextDay() { gymDate = toKey(new Date(parseDate(gymDate).setDate(parseDate(gymDate).getDate()+1))); renderGym(); }
function gymToday() { gymDate = today(); renderGym(); }

function populateBPCheckboxes() {
  document.getElementById('bpCheckboxes').innerHTML = BODY_PARTS.map(bp => `
    <div class="bp-check-item" id="bpci-${bp}" onclick="toggleBP('${bp}')"><span>${bp}</span></div>
  `).join('');
}

function toggleBP(bp) {
  if(selectedBodyParts.includes(bp)) selectedBodyParts = selectedBodyParts.filter(b=>b!==bp);
  else selectedBodyParts.push(bp);
  document.querySelectorAll('[id^="bpci-"]').forEach(el => el.classList.remove('selected'));
  selectedBodyParts.forEach(b => { const el = document.getElementById('bpci-'+b); if(el) el.classList.add('selected'); });
}

function addExerciseEntry() {
  exerciseEntries.push({ id: Date.now() });
  renderExerciseEntries();
}

function renderExerciseEntries() {
  document.getElementById('exerciseEntries').innerHTML = exerciseEntries.map((e,i) => `
    <div class="exercise-entry">
      <input type="text" placeholder="Exercise name" id="ex-name-${e.id}" />
      <input type="number" class="small-input" placeholder="Sets" id="ex-sets-${e.id}" />
      <input type="number" class="small-input" placeholder="Reps" id="ex-reps-${e.id}" />
      <input type="number" class="small-input" placeholder="kg" id="ex-weight-${e.id}" />
      <button onclick="removeExerciseEntry(${i})">✕</button>
    </div>
  `).join('');
}

function removeExerciseEntry(i) {
  exerciseEntries.splice(i, 1);
  renderExerciseEntries();
}

function saveGymDay() {
  const type = document.getElementById('gymSessionType').value;
  const duration = +document.getElementById('gymDuration').value;
  const notes = document.getElementById('gymNotes').value;
  const exercises = exerciseEntries.map(e => ({
    name: document.getElementById('ex-name-'+e.id)?.value || '',
    sets: document.getElementById('ex-sets-'+e.id)?.value || '',
    reps: document.getElementById('ex-reps-'+e.id)?.value || '',
    weight: document.getElementById('ex-weight-'+e.id)?.value || '',
  })).filter(ex => ex.name);
  const entry = { date: gymDate, type, bodyParts: [...selectedBodyParts], duration, exercises, notes };
  const all = get('gym_log') || [];
  const idx = all.findIndex(g => g.date === gymDate);
  if(idx >= 0) all[idx] = entry; else all.push(entry);
  set('gym_log', all);
  selectedBodyParts = [];
  exerciseEntries = [];
  document.getElementById('gymDuration').value = '';
  document.getElementById('gymNotes').value = '';
  document.querySelectorAll('.bp-check-item').forEach(el => el.classList.remove('selected'));
  renderExerciseEntries();
  renderGym();
  updateAchievements();
  updateDailyScore();
  renderDashboard();
  showToast('Workout saved! 💪');
}

function renderGym() {
  document.getElementById('gymDate').textContent = fmt(gymDate);
  const all = get('gym_log') || [];
  const today_entry = all.find(g => g.date === gymDate);
  // Pre-fill if entry exists
  if(today_entry) {
    document.getElementById('gymSessionType').value = today_entry.type;
    selectedBodyParts = [...(today_entry.bodyParts || [])];
    document.getElementById('gymDuration').value = today_entry.duration || '';
    document.getElementById('gymNotes').value = today_entry.notes || '';
    exerciseEntries = (today_entry.exercises || []).map((ex,i) => ({ id: Date.now()+i }));
    document.querySelectorAll('.bp-check-item').forEach(el => el.classList.remove('selected'));
    selectedBodyParts.forEach(b => { const el = document.getElementById('bpci-'+b); if(el) el.classList.add('selected'); });
    renderExerciseEntries();
    // Re-fill exercise values
    setTimeout(() => {
      (today_entry.exercises || []).forEach((ex,i) => {
        const id = exerciseEntries[i]?.id;
        if(id) {
          if(document.getElementById('ex-name-'+id)) document.getElementById('ex-name-'+id).value = ex.name;
          if(document.getElementById('ex-sets-'+id)) document.getElementById('ex-sets-'+id).value = ex.sets;
          if(document.getElementById('ex-reps-'+id)) document.getElementById('ex-reps-'+id).value = ex.reps;
          if(document.getElementById('ex-weight-'+id)) document.getElementById('ex-weight-'+id).value = ex.weight;
        }
      });
    }, 50);
  }
  // History
  const recent = all.slice().sort((a,b) => b.date.localeCompare(a.date)).slice(0, 10);
  const histHtml = recent.map(g => `
    <div class="gym-history-item">
      <div style="display:flex;justify-content:space-between;margin-bottom:4px">
        <strong style="font-size:14px">${fmt(g.date)}</strong>
        <span style="font-size:12px;color:var(--text2)">${g.type === 'rest' ? '😴 Rest Day' : `${g.duration||'?'} min`}</span>
      </div>
      ${g.bodyParts?.length ? `<div style="display:flex;gap:4px;flex-wrap:wrap;margin-bottom:6px">${g.bodyParts.map(bp=>`<span style="background:rgba(0,229,160,0.1);border:1px solid var(--accent);color:var(--accent);border-radius:10px;padding:1px 8px;font-size:11px">${bp}</span>`).join('')}</div>` : ''}
      ${g.exercises?.length ? `<div style="font-size:12px;color:var(--text2)">${g.exercises.map(ex=>`${ex.name}${ex.sets?` ${ex.sets}×${ex.reps}`:''} ${ex.weight?`@ ${ex.weight}kg`:''}`).join(' · ')}</div>` : ''}
      ${g.notes ? `<div style="font-size:12px;color:var(--text3);margin-top:4px;font-style:italic">${g.notes}</div>` : ''}
    </div>
  `).join('') || '<div class="empty-state"><span class="empty-icon">💪</span>No workouts logged yet</div>';
  document.getElementById('gymHistory').innerHTML = histHtml;
}

// ============================================================
// CARDIO TRACKER
// ============================================================
let cardioDate = today();
const CARDIO_MET = {
  'Running':9,'Walking':3.5,'Swimming':7,'Treadmill Walking':3.5,'Treadmill Running':9,
  'Cycling':7,'Stationary Bike':6,'Elliptical':5,'Stair Climber':8,'Jump Rope':11,
  'HIIT':10,'Football':7,'Badminton':6,'Cricket':5,'Basketball':7,'Yoga':2.5,'Dancing':4,'Custom Activity':5
};
const INTENSITY_MULT = { 'Low':0.8, 'Medium':1.0, 'High':1.2, 'Very High':1.4 };

function initCardioDates() { cardioDate = today(); renderCardio(); }
function cardioPrevDay() { cardioDate = toKey(new Date(parseDate(cardioDate).setDate(parseDate(cardioDate).getDate()-1))); renderCardio(); }
function cardioNextDay() { cardioDate = toKey(new Date(parseDate(cardioDate).setDate(parseDate(cardioDate).getDate()+1))); renderCardio(); }
function cardioToday() { cardioDate = today(); renderCardio(); }

function getCardioWeight() { return get('cardio_weight') || 109; }
function saveCardioWeight() {
  const v = +document.getElementById('cardioWeight').value;
  if(v > 0) { set('cardio_weight', v); document.getElementById('cardioWeightDisplay').textContent = v + ' kg'; showToast('Weight updated!'); }
}

document.getElementById('cardioActivity').addEventListener('change', function() {
  document.getElementById('customActivityRow').style.display = this.value === 'Custom Activity' ? '' : 'none';
});

function estimateCardioCalories() {
  const activity = document.getElementById('cardioActivity').value;
  const customName = document.getElementById('customActivityName').value;
  const h = +document.getElementById('cardioDurationH').value || 0;
  const m = +document.getElementById('cardioDurationM').value || 0;
  const minutes = h*60 + m;
  const intensity = document.getElementById('cardioIntensity').value;
  const weight = getCardioWeight();
  const met = CARDIO_MET[activity] || 5;
  const mult = INTENSITY_MULT[intensity] || 1;
  const cal = Math.round((met * mult * weight * minutes) / 60);
  document.getElementById('cardioCalories').value = cal;
  showToast(`Estimated: ${cal} kcal`);
}

function addCardioSession() {
  const activity = document.getElementById('cardioActivity').value;
  const customName = document.getElementById('customActivityName').value;
  const h = +document.getElementById('cardioDurationH').value || 0;
  const m = +document.getElementById('cardioDurationM').value || 0;
  const minutes = h*60 + m;
  if(minutes <= 0) { showToast('Enter a duration'); return; }
  const intensity = document.getElementById('cardioIntensity').value;
  const distance = +document.getElementById('cardioDistance').value || 0;
  let cal = +document.getElementById('cardioCalories').value || 0;
  const notes = document.getElementById('cardioNotes').value;
  const actName = activity === 'Custom Activity' ? (customName || 'Custom') : activity;
  if(!cal) {
    const weight = getCardioWeight();
    const met = CARDIO_MET[activity] || 5;
    const mult = INTENSITY_MULT[intensity] || 1;
    cal = Math.round((met * mult * weight * minutes) / 60);
  }
  const sessions = get('cardio_' + cardioDate) || [];
  sessions.push({ id: Date.now(), activity: actName, h, m, minutes, intensity, distance, cal, notes });
  set('cardio_' + cardioDate, sessions);
  // Clear form
  ['cardioDurationH','cardioDurationM','cardioDistance','cardioCalories','cardioNotes'].forEach(id => document.getElementById(id).value = '');
  renderCardio();
  updateStreaks();
  updateDailyScore();
  renderDashboard();
  showToast(`${actName} logged! 🏃`);
}

function deleteCardioSession(id) {
  let sessions = get('cardio_' + cardioDate) || [];
  sessions = sessions.filter(s => s.id !== id);
  set('cardio_' + cardioDate, sessions);
  renderCardio();
  renderDashboard();
}

function getCardioMinutes(date) {
  const sessions = get('cardio_' + date) || [];
  return sessions.reduce((s,c) => s + c.minutes, 0);
}

function renderCardio() {
  document.getElementById('cardioDate').textContent = fmt(cardioDate);
  const w = getCardioWeight();
  document.getElementById('cardioWeightDisplay').textContent = w + ' kg';
  document.getElementById('cardioWeight').value = w;
  const sessions = get('cardio_' + cardioDate) || [];
  const html = sessions.map(s => `
    <div class="cardio-session-item">
      <span class="cs-activity">${s.activity}</span>
      <span class="cs-details">${s.h?s.h+'h ':''} ${s.m||s.minutes%60}min · ${s.intensity}${s.distance?` · ${s.distance}km`:''}</span>
      <span class="cs-cal">${s.cal} kcal</span>
      ${s.notes?`<span style="font-size:12px;color:var(--text3)">${s.notes}</span>`:''}
      <button class="cs-del" onclick="deleteCardioSession(${s.id})">✕</button>
    </div>
  `).join('') || '<div class="empty-state"><span class="empty-icon">🏃</span>No sessions today</div>';
  document.getElementById('cardioTodaySessions').innerHTML = html;
  // Scores
  const todayMins = getCardioMinutes(cardioDate);
  document.getElementById('csc-daily').textContent = Math.min(100, Math.round(todayMins/30*100)) + '%';
  const d = new Date(); let wsum=0;
  for(let i=6;i>=0;i--) { const dd=new Date(d); dd.setDate(d.getDate()-i); wsum+=getCardioMinutes(toKey(dd)); }
  document.getElementById('csc-weekly').textContent = Math.round(wsum) + ' min';
  const mn = new Date(); const days = new Date(mn.getFullYear(), mn.getMonth()+1, 0).getDate();
  let msum=0; for(let i=1;i<=days;i++) msum+=getCardioMinutes(toKey(new Date(mn.getFullYear(),mn.getMonth(),i)));
  document.getElementById('csc-monthly').textContent = Math.round(msum) + ' min';
}

// ============================================================
// PR TRACKER
// ============================================================
function addPR() {
  const exercise = document.getElementById('prExercise').value.trim();
  const weight = +document.getElementById('prWeight').value;
  const reps = +document.getElementById('prReps').value;
  const date = document.getElementById('prDate').value || today();
  const notes = document.getElementById('prNotes').value;
  if(!exercise || !weight) { showToast('Enter exercise and weight'); return; }
  const prs = get('pr_log') || [];
  prs.push({ id: Date.now(), exercise, weight, reps, date, notes });
  set('pr_log', prs);
  ['prExercise','prWeight','prReps','prNotes'].forEach(id => document.getElementById(id).value = '');
  document.getElementById('prDate').value = today();
  renderPRs();
  updateAchievements();
  showToast(`PR saved! 🏆`);
}

function deletePR(id) {
  let prs = get('pr_log') || [];
  prs = prs.filter(p => p.id !== id);
  set('pr_log', prs);
  renderPRs();
}

function renderPRs() {
  const prs = get('pr_log') || [];
  const search = (document.getElementById('prSearch')?.value||'').toLowerCase();
  document.getElementById('prTotal').textContent = prs.length;
  // Strongest by weight
  const byExercise = {};
  prs.forEach(p => {
    if(!byExercise[p.exercise]) byExercise[p.exercise] = [];
    byExercise[p.exercise].push(p);
  });
  let strongest = '', strongestW = 0;
  Object.keys(byExercise).forEach(ex => {
    const max = Math.max(...byExercise[ex].map(p=>p.weight));
    if(max > strongestW) { strongest = ex; strongestW = max; }
  });
  document.getElementById('prStrongest').textContent = strongest ? `${strongest} (${strongestW}kg)` : '—';
  // Most improved
  let mostImproved = '', bestGain = 0;
  Object.keys(byExercise).forEach(ex => {
    if(byExercise[ex].length >= 2) {
      const sorted = [...byExercise[ex]].sort((a,b)=>a.date.localeCompare(b.date));
      const gain = sorted[sorted.length-1].weight - sorted[0].weight;
      if(gain > bestGain) { mostImproved = ex; bestGain = gain; }
    }
  });
  document.getElementById('prMostImproved').textContent = mostImproved ? `${mostImproved} (+${bestGain}kg)` : '—';
  // List
  const filtered = prs.filter(p => !search || p.exercise.toLowerCase().includes(search));
  const grouped = {};
  filtered.forEach(p => { if(!grouped[p.exercise]) grouped[p.exercise]=[]; grouped[p.exercise].push(p); });
  if(!Object.keys(grouped).length) {
    document.getElementById('prList').innerHTML = '<div class="empty-state"><span class="empty-icon">🏆</span>No PRs yet. Start logging!</div>';
    return;
  }
  const html = Object.keys(grouped).sort().map(ex => {
    const entries = grouped[ex].sort((a,b) => b.weight - a.weight);
    const maxW = Math.max(...entries.map(p=>p.weight));
    return `<div class="pr-exercise-group">
      <div class="pr-exercise-name">${ex}</div>
      ${entries.map(p => `
        <div class="pr-entry">
          <span class="pr-badge ${p.weight===maxW?'pr-best':''}">${p.weight}kg × ${p.reps}</span>
          <span style="font-size:12px;color:var(--text2)">${fmt(p.date)}</span>
          ${p.notes?`<span style="font-size:12px;color:var(--text3)">${p.notes}</span>`:''}
          <button class="pr-del" onclick="deletePR(${p.id})">✕</button>
        </div>
      `).join('')}
    </div>`;
  }).join('');
  document.getElementById('prList').innerHTML = html;
}

// ============================================================
// BODY PARTS
// ============================================================
function renderBodyParts() {
  const gymLog = get('gym_log') || [];
  const counts = {};
  BODY_PARTS.forEach(bp => counts[bp] = 0);
  const d = new Date();
  const thirtyDaysAgo = toKey(new Date(d.setDate(d.getDate()-30)));
  gymLog.filter(g => g.date >= thirtyDaysAgo).forEach(g => {
    (g.bodyParts||[]).forEach(bp => { if(counts[bp]!==undefined) counts[bp]++; });
  });
  document.getElementById('bpOverview').innerHTML = BODY_PARTS.map(bp => `
    <div class="bp-card">
      <div class="bp-card-name">${bp}</div>
      <div class="bp-card-count">${counts[bp]}</div>
      <div class="bp-card-label">sessions</div>
    </div>
  `).join('');
  // Frequency chart
  const maxCount = Math.max(...Object.values(counts), 1);
  document.getElementById('bpFreqChart').innerHTML = `
    <div class="bp-freq-panel" style="padding:20px">
      <div class="bp-freq-chart" style="display:flex;gap:6px;align-items:flex-end;height:140px">
        ${BODY_PARTS.map(bp => `
          <div style="flex:1;display:flex;flex-direction:column;align-items:center;gap:4px">
            <span style="font-size:9px;color:var(--text3);font-family:var(--mono)">${counts[bp]}</span>
            <div style="width:100%;background:var(--accent);border-radius:4px 4px 0 0;height:${Math.round((counts[bp]/maxCount)*100)}px;min-height:2px;transition:height 0.5s"></div>
            <span style="font-size:8px;color:var(--text2);writing-mode:vertical-rl;height:60px;overflow:hidden">${bp}</span>
          </div>
        `).join('')}
      </div>
    </div>
  `;
}

// ============================================================
// WEIGHT & BODY TRACKER
// ============================================================
function saveWeeklyEntry() {
  const entry = {
    date: document.getElementById('we-date').value || today(),
    weight: +document.getElementById('we-weight').value,
    height: +document.getElementById('we-height').value,
    bf: +document.getElementById('we-bf').value,
    muscle: +document.getElementById('we-muscle').value,
    bmi: +document.getElementById('we-bmi').value,
    visceral: +document.getElementById('we-visceral').value,
    bodyWater: +document.getElementById('we-water').value,
    protein: +document.getElementById('we-protein').value,
    bone: +document.getElementById('we-bone').value,
    metAge: +document.getElementById('we-metage').value,
    lbm: +document.getElementById('we-lbm').value,
  };
  if(!entry.weight) { showToast('Enter at least weight'); return; }
  // Handle scale photo
  const photoInput = document.getElementById('we-scalePhoto');
  if(photoInput.files[0]) {
    const reader = new FileReader();
    reader.onload = e => {
      entry.scalePhoto = e.target.result;
      saveWeeklyEntryData(entry);
    };
    reader.readAsDataURL(photoInput.files[0]);
  } else {
    saveWeeklyEntryData(entry);
  }
}

function saveWeeklyEntryData(entry) {
  const all = get('weekly_entries') || [];
  const idx = all.findIndex(e => e.date === entry.date);
  if(idx >= 0) all[idx] = entry; else all.push(entry);
  set('weekly_entries', all);
  renderWeight();
  updateAchievements();
  showToast('Check-in saved! ⚖️');
}

function renderWeight() {
  const all = (get('weekly_entries') || []).sort((a,b) => b.date.localeCompare(a.date));
  if(!all.length) {
    document.getElementById('weightHistory').innerHTML = '<div class="empty-state"><span class="empty-icon">⚖️</span>No check-ins yet</div>';
    document.getElementById('monthlyReport').innerHTML = '<div class="empty-state">No data for report</div>';
    return;
  }
  const histHtml = all.map(e => `
    <div class="weight-entry-row">
      <span class="we-date-lbl">${fmt(e.date)}</span>
      ${e.weight?`<span class="we-val highlight">${e.weight}kg</span>`:''}
      ${e.bf?`<span class="we-val">BF: ${e.bf}%</span>`:''}
      ${e.muscle?`<span class="we-val">Muscle: ${e.muscle}kg</span>`:''}
      ${e.bmi?`<span class="we-val">BMI: ${e.bmi}</span>`:''}
      ${e.visceral?`<span class="we-val">Visceral: ${e.visceral}</span>`:''}
      ${e.lbm?`<span class="we-val">LBM: ${e.lbm}kg</span>`:''}
      ${e.scalePhoto?`<img src="${e.scalePhoto}" style="height:40px;border-radius:4px;cursor:pointer" onclick="window.open('${e.scalePhoto}')" />`:''}
    </div>
  `).join('');
  document.getElementById('weightHistory').innerHTML = histHtml;
  // Monthly report
  const mn = new Date();
  const monthStr = `${mn.getFullYear()}-${String(mn.getMonth()+1).padStart(2,'0')}`;
  const monthEntries = all.filter(e => e.date.startsWith(monthStr));
  if(monthEntries.length >= 2) {
    const first = monthEntries[monthEntries.length-1];
    const last = monthEntries[0];
    const weightChange = (last.weight - first.weight).toFixed(1);
    const bfChange = first.bf && last.bf ? (last.bf - first.bf).toFixed(1) : null;
    const muscleChange = first.muscle && last.muscle ? (last.muscle - first.muscle).toFixed(1) : null;
    document.getElementById('monthlyReport').innerHTML = `
      <div class="report-grid">
        <div class="report-item"><div class="report-item-label">Start Weight</div><div class="report-item-val">${first.weight}kg</div></div>
        <div class="report-item"><div class="report-item-label">End Weight</div><div class="report-item-val">${last.weight}kg</div></div>
        <div class="report-item"><div class="report-item-label">Weight Change</div><div class="report-item-val ${weightChange>0?'positive':'negative'}">${weightChange>0?'+':''}${weightChange}kg</div></div>
        ${bfChange!==null?`<div class="report-item"><div class="report-item-label">Body Fat Change</div><div class="report-item-val ${bfChange>0?'positive':'negative'}">${bfChange>0?'+':''}${bfChange}%</div></div>`:''}
        ${muscleChange!==null?`<div class="report-item"><div class="report-item-label">Muscle Change</div><div class="report-item-val ${muscleChange>0?'negative':'positive'}">${muscleChange>0?'+':''}${muscleChange}kg</div></div>`:''}
        <div class="report-item"><div class="report-item-label">Check-ins</div><div class="report-item-val">${monthEntries.length}</div></div>
      </div>
    `;
  } else {
    document.getElementById('monthlyReport').innerHTML = '<div class="empty-state">Need at least 2 check-ins for a report</div>';
  }
  // Update dashboard
  if(all[0]) {
    document.getElementById('dd-weight').textContent = all[0].weight + ' kg';
  }
}

// ============================================================
// SLEEP TRACKER
// ============================================================
let sleepDate = today();
function initSleepDates() { sleepDate = today(); renderSleep(); }
function sleepPrevDay() { sleepDate = toKey(new Date(parseDate(sleepDate).setDate(parseDate(sleepDate).getDate()-1))); renderSleep(); }
function sleepNextDay() { sleepDate = toKey(new Date(parseDate(sleepDate).setDate(parseDate(sleepDate).getDate()+1))); renderSleep(); }
function sleepToday() { sleepDate = today(); renderSleep(); }

function saveSleep() {
  const bed = document.getElementById('sleepBed').value;
  const wake = document.getElementById('sleepWake').value;
  const quality = +document.getElementById('sleepQuality').value;
  const notes = document.getElementById('sleepNotes').value;
  if(!bed || !wake) { showToast('Enter bed and wake time'); return; }
  let hours = 0;
  if(bed && wake) {
    const [bh,bm] = bed.split(':').map(Number);
    const [wh,wm] = wake.split(':').map(Number);
    let mins = (wh*60+wm) - (bh*60+bm);
    if(mins < 0) mins += 1440;
    hours = +(mins/60).toFixed(1);
  }
  set('sleep_' + sleepDate, { bed, wake, hours, quality, notes, date: sleepDate });
  renderSleep();
  updateDailyScore();
  renderDashboard();
  showToast(`${hours}h sleep logged 😴`);
}

function getSleepHours(date) {
  const d = get('sleep_' + date);
  return d ? d.hours : 0;
}

function renderSleep() {
  document.getElementById('sleepDate').textContent = fmt(sleepDate);
  const data = get('sleep_' + sleepDate);
  if(data) {
    document.getElementById('sleepBed').value = data.bed || '';
    document.getElementById('sleepWake').value = data.wake || '';
    document.getElementById('sleepQuality').value = data.quality || 7;
    document.getElementById('sleepQualityVal').textContent = data.quality || 7;
    document.getElementById('sleepNotes').value = data.notes || '';
    document.getElementById('sleepTodayInfo').innerHTML = `
      <div class="sleep-summary">
        <div class="sleep-hours">${data.hours}h</div>
        <div class="sleep-meta">
          <div>Bedtime: <strong>${data.bed}</strong></div>
          <div>Wake: <strong>${data.wake}</strong></div>
          <div>Quality: <strong>${data.quality}/10</strong></div>
          ${data.notes?`<div style="margin-top:4px;font-style:italic">${data.notes}</div>`:''}
        </div>
      </div>
    `;
    document.getElementById('dd-sleep').textContent = data.hours + ' hrs';
  } else {
    document.getElementById('sleepTodayInfo').innerHTML = '<div class="empty-state"><span class="empty-icon">😴</span>No sleep logged for this day</div>';
  }
  // History
  const d = new Date();
  let histHtml = '';
  for(let i=6;i>=0;i--) {
    const dd = new Date(d); dd.setDate(d.getDate()-i);
    const k = toKey(dd);
    const sd = get('sleep_'+k);
    histHtml += `<div class="sleep-entry-row">
      <span class="we-date-lbl">${dayNames[dd.getDay()]} ${dd.getDate()}</span>
      ${sd?`<span class="we-val">${sd.hours}h</span><span class="we-val">${sd.bed}→${sd.wake}</span><span class="we-val">Q: ${sd.quality}/10</span>`:
      `<span style="color:var(--text3)">—</span>`}
    </div>`;
  }
  document.getElementById('sleepHistory').innerHTML = histHtml;
}

// ============================================================
// MOOD & ENERGY
// ============================================================
let moodDate = today();
let selectedMoodVal = 0;
function initMoodDates() { moodDate = today(); renderMood(); }
function moodPrevDay() { moodDate = toKey(new Date(parseDate(moodDate).setDate(parseDate(moodDate).getDate()-1))); renderMood(); }
function moodNextDay() { moodDate = toKey(new Date(parseDate(moodDate).setDate(parseDate(moodDate).getDate()+1))); renderMood(); }
function moodToday() { moodDate = today(); renderMood(); }

function selectMood(v) {
  selectedMoodVal = v;
  document.getElementById('moodValue').value = v;
  document.querySelectorAll('.emoji-btn').forEach((btn,i) => btn.classList.toggle('selected', i === v-1));
}

function saveMood() {
  const mood = +document.getElementById('moodValue').value;
  const energy = +document.getElementById('energyLevel').value;
  const stress = +document.getElementById('stressLevel').value;
  const notes = document.getElementById('moodNotes').value;
  if(!mood) { showToast('Select a mood emoji'); return; }
  set('mood_' + moodDate, { mood, energy, stress, notes, date: moodDate });
  renderMood();
  showToast('Mood saved!');
}

const MOOD_EMOJIS = ['','😞','😕','😐','🙂','😄','🤩'];

function renderMood() {
  document.getElementById('moodDate').textContent = fmt(moodDate);
  const data = get('mood_' + moodDate);
  if(data) {
    document.getElementById('moodValue').value = data.mood;
    selectMood(data.mood);
    document.getElementById('energyLevel').value = data.energy;
    document.getElementById('energyVal').textContent = data.energy;
    document.getElementById('stressLevel').value = data.stress;
    document.getElementById('stressVal').textContent = data.stress;
    document.getElementById('moodNotes').value = data.notes || '';
    document.getElementById('moodTodayInfo').innerHTML = `
      <div style="display:flex;gap:24px;align-items:center;padding:16px">
        <span style="font-size:48px">${MOOD_EMOJIS[data.mood]}</span>
        <div>
          <div>Energy: <strong style="color:var(--accent)">${data.energy}/10</strong></div>
          <div>Stress: <strong style="color:var(--orange)">${data.stress}/10</strong></div>
          ${data.notes?`<div style="font-size:13px;color:var(--text2);margin-top:4px">${data.notes}</div>`:''}
        </div>
      </div>
    `;
  } else {
    document.getElementById('moodTodayInfo').innerHTML = '<div class="empty-state"><span class="empty-icon">😊</span>No mood logged for this day</div>';
  }
  // History
  const d = new Date();
  let html = '';
  for(let i=6;i>=0;i--) {
    const dd = new Date(d); dd.setDate(d.getDate()-i);
    const k = toKey(dd);
    const md = get('mood_'+k);
    html += `<div class="mood-row">
      <span style="min-width:36px;color:var(--text2);font-size:12px">${dayNames[dd.getDay()]}</span>
      ${md?`<span style="font-size:20px">${MOOD_EMOJIS[md.mood]}</span><span style="font-size:12px;color:var(--blue)">E:${md.energy}</span><span style="font-size:12px;color:var(--orange)">S:${md.stress}</span>`:
      `<span style="color:var(--text3)">—</span>`}
    </div>`;
  }
  document.getElementById('moodHistory').innerHTML = html;
}

// ============================================================
// PROGRESS PHOTOS
// ============================================================
const tempPhotos = {};

function previewPhoto(type, input) {
  if(input.files[0]) {
    const reader = new FileReader();
    reader.onload = e => {
      tempPhotos[type] = e.target.result;
      const prev = document.getElementById('prev' + type.charAt(0).toUpperCase() + type.slice(1));
      if(prev) prev.innerHTML = `<img src="${e.target.result}" />`;
    };
    reader.readAsDataURL(input.files[0]);
  }
}

function savePhotos() {
  const date = document.getElementById('photoDate').value || today();
  const notes = document.getElementById('photoNotes').value;
  const photos = get('photos') || [];
  const entry = { date, notes, front: tempPhotos.front || null, side: tempPhotos.side || null, back: tempPhotos.back || null, id: Date.now() };
  const idx = photos.findIndex(p => p.date === date);
  if(idx >= 0) photos[idx] = entry; else photos.push(entry);
  set('photos', photos);
  Object.keys(tempPhotos).forEach(k => delete tempPhotos[k]);
  renderPhotos();
  showToast('Photos saved! 📸');
}

function renderPhotos() {
  const photos = (get('photos') || []).sort((a,b) => b.date.localeCompare(a.date));
  if(!photos.length) { document.getElementById('photoGallery').innerHTML = '<div class="empty-state"><span class="empty-icon">📸</span>No photos yet</div>'; return; }
  const byMonth = {};
  photos.forEach(p => {
    const m = p.date.substring(0, 7);
    if(!byMonth[m]) byMonth[m] = [];
    byMonth[m].push(p);
  });
  document.getElementById('photoGallery').innerHTML = Object.keys(byMonth).sort().reverse().map(m => {
    const [y,mo] = m.split('-');
    return `<div class="photo-month-group">
      <div class="photo-month-title">${monthNames[parseInt(mo)-1]} ${y}</div>
      ${byMonth[m].map(p => `
        <div style="margin-bottom:16px">
          <div style="font-size:12px;color:var(--text2);margin-bottom:8px">${fmt(p.date)} ${p.notes?`— ${p.notes}`:''}</div>
          <div class="photo-month-grid">
            ${p.front?`<div><div style="font-size:10px;color:var(--text3);margin-bottom:4px">FRONT</div><img class="photo-thumb" src="${p.front}" onclick="window.open('${p.front}')" /></div>`:'<div></div>'}
            ${p.side?`<div><div style="font-size:10px;color:var(--text3);margin-bottom:4px">SIDE</div><img class="photo-thumb" src="${p.side}" onclick="window.open('${p.side}')" /></div>`:'<div></div>'}
            ${p.back?`<div><div style="font-size:10px;color:var(--text3);margin-bottom:4px">BACK</div><img class="photo-thumb" src="${p.back}" onclick="window.open('${p.back}')" /></div>`:'<div></div>'}
          </div>
        </div>
      `).join('')}
    </div>`;
  }).join('');
}

// ============================================================
// JOURNAL
// ============================================================
function saveJournalEntry() {
  const date = document.getElementById('journalDate').value || today();
  const title = document.getElementById('journalTitle').value.trim();
  const body = document.getElementById('journalBody').value.trim();
  const tags = document.getElementById('journalTags').value.split(',').map(t=>t.trim()).filter(Boolean);
  if(!title || !body) { showToast('Enter title and content'); return; }
  const entries = get('journal') || [];
  entries.push({ id: Date.now(), date, title, body, tags });
  set('journal', entries);
  document.getElementById('journalTitle').value = '';
  document.getElementById('journalBody').value = '';
  document.getElementById('journalTags').value = '';
  renderJournalEntries();
  showToast('Entry saved! 📓');
}

function deleteJournalEntry(id) {
  if(!confirm('Delete this entry?')) return;
  let entries = get('journal') || [];
  entries = entries.filter(e => e.id !== id);
  set('journal', entries);
  renderJournalEntries();
}

function renderJournalEntries() {
  const entries = (get('journal') || []).sort((a,b) => b.date.localeCompare(a.date));
  const search = (document.getElementById('journalSearch')?.value||'').toLowerCase();
  const filtered = entries.filter(e => !search || e.title.toLowerCase().includes(search) || e.body.toLowerCase().includes(search));
  if(!filtered.length) { document.getElementById('journalList').innerHTML = '<div class="empty-state"><span class="empty-icon">📓</span>No entries yet</div>'; return; }
  document.getElementById('journalList').innerHTML = filtered.map(e => `
    <div class="journal-entry">
      <div class="je-header">
        <span class="je-date">${fmt(e.date)}</span>
        <span class="je-title">${e.title}</span>
        <button class="je-del" onclick="deleteJournalEntry(${e.id})">✕</button>
      </div>
      <div class="je-body">${e.body.substring(0,300)}${e.body.length>300?'...':''}</div>
      ${e.tags?.length?`<div class="je-tags">${e.tags.map(t=>`<span class="je-tag">#${t}</span>`).join('')}</div>`:''}
    </div>
  `).join('');
}

// ============================================================
// ANALYTICS
// ============================================================
function showAnalyticTab(tab) {
  document.querySelectorAll('.atab').forEach(t => t.classList.remove('active'));
  document.querySelectorAll('.atab-panel').forEach(p => p.classList.remove('active'));
  document.querySelector(`.atab[onclick="showAnalyticTab('${tab}')"]`)?.classList.add('active');
  document.getElementById('analytics-' + tab)?.classList.add('active');
  renderAnalyticsTab(tab);
}

function renderAnalytics() { renderAnalyticsTab('overview'); }

function renderAnalyticsTab(tab) {
  const d = new Date();
  const last7 = Array.from({length:7},(_,i)=>{ const dd=new Date(d); dd.setDate(d.getDate()-6+i); return toKey(dd); });
  if(tab === 'overview') {
    const scores = last7.map(dt => getDailyScore(dt));
    document.getElementById('analyticsOverview').innerHTML = `
      <div class="analytics-grid">
        <div class="analytics-card">
          <h4>Daily Scores (Last 7 Days)</h4>
          <div class="bar-chart">
            ${last7.map((dt,i) => `
              <div class="bar-item">
                <span class="bar-val">${scores[i]}</span>
                <div class="bar-fill" style="height:${scores[i]}%;background:${scores[i]>=80?'var(--accent)':scores[i]>=50?'var(--blue)':'var(--orange)'}"></div>
                <span class="bar-label">${dayNames[parseDate(dt).getDay()]}</span>
              </div>
            `).join('')}
          </div>
        </div>
        <div class="analytics-card">
          <h4>This Month Summary</h4>
          <div style="display:flex;flex-direction:column;gap:12px">
            ${[
              ['Diet Avg', getMonthDietScore()+'%', 'var(--accent)'],
              ['Gym Sessions', (get('gym_log')||[]).filter(g=>g.date.startsWith(toKey(new Date()).substring(0,7))&&g.type!=='rest').length, 'var(--blue)'],
              ['Total Cardio', getMonthCardioMins()+' min', 'var(--orange)'],
              ['Avg Water', getMonthAvgWater()+'L', 'var(--blue)'],
            ].map(([l,v,c])=>`<div style="display:flex;justify-content:space-between;align-items:center;padding:8px 0;border-bottom:1px solid var(--border)"><span style="color:var(--text2)">${l}</span><strong style="color:${c};font-family:var(--mono)">${v}</strong></div>`).join('')}
          </div>
        </div>
      </div>
    `;
  } else if(tab === 'diet') {
    const dietScores = last7.map(dt => getDietCompletion(dt));
    const calData = last7.map(dt => {
      const data = getDietData(dt); let cal=0;
      MEALS_TEMPLATE.forEach(m=>m.items.forEach(it=>{ if(data.checked[it.id]) cal+=it.cal; }));
      return cal;
    });
    document.getElementById('analyticsDiet').innerHTML = `
      <div class="analytics-grid">
        <div class="analytics-card">
          <h4>Diet Completion % (Last 7 Days)</h4>
          <div class="bar-chart">
            ${last7.map((dt,i)=>`<div class="bar-item"><span class="bar-val">${dietScores[i]}%</span><div class="bar-fill" style="height:${dietScores[i]}%;background:var(--accent)"></div><span class="bar-label">${dayNames[parseDate(dt).getDay()]}</span></div>`).join('')}
          </div>
        </div>
        <div class="analytics-card">
          <h4>Calories (Last 7 Days)</h4>
          <div class="bar-chart">
            ${last7.map((dt,i)=>`<div class="bar-item"><span class="bar-val">${calData[i]}</span><div class="bar-fill" style="height:${Math.round((calData[i]/2400)*100)}%;background:var(--orange)"></div><span class="bar-label">${dayNames[parseDate(dt).getDay()]}</span></div>`).join('')}
          </div>
        </div>
        <div class="analytics-card" style="grid-column:1/-1">
          <h4>Supplement Completion (Last 7 Days)</h4>
          <div class="bar-chart">
            ${last7.map(dt=>{const pct=getSuppCompletion(dt);return`<div class="bar-item"><span class="bar-val">${pct}%</span><div class="bar-fill" style="height:${pct}%;background:var(--purple)"></div><span class="bar-label">${dayNames[parseDate(dt).getDay()]}</span></div>`;}).join('')}
          </div>
        </div>
      </div>
    `;
  } else if(tab === 'fitness') {
    const gymDays = last7.map(dt => { const log = get('gym_log')||[]; return log.find(g=>g.date===dt&&g.type!=='rest')?1:0; });
    const cardioMins = last7.map(dt => getCardioMinutes(dt));
    const maxMins = Math.max(...cardioMins, 1);
    document.getElementById('analyticsFitness').innerHTML = `
      <div class="analytics-grid">
        <div class="analytics-card">
          <h4>Gym Days (Last 7 Days)</h4>
          <div class="bar-chart">
            ${last7.map((dt,i)=>`<div class="bar-item"><div class="bar-fill" style="height:${gymDays[i]*100}%;background:var(--accent)"></div><span class="bar-label">${dayNames[parseDate(dt).getDay()]}</span></div>`).join('')}
          </div>
        </div>
        <div class="analytics-card">
          <h4>Cardio Minutes (Last 7 Days)</h4>
          <div class="bar-chart">
            ${last7.map((dt,i)=>`<div class="bar-item"><span class="bar-val">${cardioMins[i]}</span><div class="bar-fill" style="height:${Math.round((cardioMins[i]/maxMins)*100)}%;background:var(--orange)"></div><span class="bar-label">${dayNames[parseDate(dt).getDay()]}</span></div>`).join('')}
          </div>
        </div>
      </div>
    `;
  } else if(tab === 'body') {
    const entries = (get('weekly_entries')||[]).sort((a,b)=>a.date.localeCompare(b.date)).slice(-8);
    const maxW = Math.max(...entries.map(e=>e.weight||0), 1);
    document.getElementById('analyticsBody').innerHTML = `
      <div class="analytics-grid">
        <div class="analytics-card" style="grid-column:1/-1">
          <h4>Weight Trend</h4>
          ${entries.length<2?'<div class="empty-state">Need more check-ins</div>':`
          <div class="bar-chart" style="height:140px">
            ${entries.map(e=>`<div class="bar-item"><span class="bar-val" style="font-size:8px">${e.weight}</span><div class="bar-fill" style="height:${Math.round((e.weight/maxW)*100)}%;background:var(--blue)"></div><span class="bar-label">${e.date.substring(5)}</span></div>`).join('')}
          </div>`}
        </div>
        ${entries.some(e=>e.bf)?`
        <div class="analytics-card" style="grid-column:1/-1">
          <h4>Body Fat % Trend</h4>
          <div class="bar-chart" style="height:100px">
            ${entries.filter(e=>e.bf).map(e=>{const maxBF=Math.max(...entries.filter(x=>x.bf).map(x=>x.bf));return`<div class="bar-item"><span class="bar-val" style="font-size:8px">${e.bf}%</span><div class="bar-fill" style="height:${Math.round((e.bf/maxBF)*100)}%;background:var(--red)"></div><span class="bar-label">${e.date.substring(5)}</span></div>`;}).join('')}
          </div>
        </div>`:''}
      </div>
    `;
  } else if(tab === 'wellness') {
    const sleepData = last7.map(dt => getSleepHours(dt));
    const moodData = last7.map(dt => { const m=get('mood_'+dt); return m?m.mood:0; });
    const energyData = last7.map(dt => { const m=get('mood_'+dt); return m?m.energy:0; });
    const maxSleep = Math.max(...sleepData, 1);
    document.getElementById('analyticsWellness').innerHTML = `
      <div class="analytics-grid">
        <div class="analytics-card">
          <h4>Sleep Hours (Last 7 Days)</h4>
          <div class="bar-chart">
            ${last7.map((dt,i)=>`<div class="bar-item"><span class="bar-val">${sleepData[i]||0}h</span><div class="bar-fill" style="height:${Math.round((sleepData[i]/maxSleep)*100)}%;background:var(--purple)"></div><span class="bar-label">${dayNames[parseDate(dt).getDay()]}</span></div>`).join('')}
          </div>
        </div>
        <div class="analytics-card">
          <h4>Mood & Energy (Last 7 Days)</h4>
          <div style="display:flex;gap:8px;align-items:flex-end;height:100px">
            ${last7.map((dt,i)=>`<div style="flex:1;display:flex;flex-direction:column;gap:2px;align-items:center">
              ${moodData[i]?`<span style="font-size:18px">${MOOD_EMOJIS[moodData[i]]}</span>`:'<span style="font-size:12px;color:var(--text3)">—</span>'}
              <div style="width:100%;background:var(--bg3);border-radius:4px;height:40px;display:flex;align-items:flex-end;overflow:hidden">
                <div style="width:100%;background:var(--accent);height:${(energyData[i]/10)*100}%;border-radius:4px 4px 0 0"></div>
              </div>
              <span style="font-size:9px;color:var(--text2)">${dayNames[parseDate(dt).getDay()]}</span>
            </div>`).join('')}
          </div>
        </div>
        <div class="analytics-card">
          <h4>Water (Last 7 Days)</h4>
          <div class="bar-chart">
            ${last7.map(dt=>{const w=getWaterData(dt);const pct=Math.round((w.total/WATER_GOAL)*100);return`<div class="bar-item"><span class="bar-val">${(w.total/1000).toFixed(1)}L</span><div class="bar-fill" style="height:${pct}%;background:var(--blue)"></div><span class="bar-label">${dayNames[parseDate(dt).getDay()]}</span></div>`;}).join('')}
          </div>
        </div>
      </div>
    `;
  }
}

function getMonthCardioMins() {
  const mn = new Date(); const days = new Date(mn.getFullYear(), mn.getMonth()+1,0).getDate();
  let sum=0;
  for(let i=1;i<=days;i++) sum+=getCardioMinutes(toKey(new Date(mn.getFullYear(),mn.getMonth(),i)));
  return sum;
}

function getMonthAvgWater() {
  const mn = new Date(); const days = new Date(mn.getFullYear(), mn.getMonth()+1,0).getDate();
  let sum=0,count=0;
  for(let i=1;i<=days;i++) { const d=getWaterData(toKey(new Date(mn.getFullYear(),mn.getMonth(),i))); if(d.total>0){sum+=d.total;count++;} }
  return count ? (sum/count/1000).toFixed(1) : 0;
}

// ============================================================
// DAILY SCORE
// ============================================================
function getDailyScore(date) {
  let score = 0;
  // Diet (30)
  score += Math.round(getDietCompletion(date) * 0.30);
  // Gym (20)
  const gymLog = get('gym_log') || [];
  const gymEntry = gymLog.find(g => g.date === date);
  if(gymEntry && gymEntry.type !== 'rest') score += 20;
  else if(gymEntry && gymEntry.type === 'rest') score += 10;
  // Cardio (15)
  const cardioMins = getCardioMinutes(date);
  score += Math.min(15, Math.round((cardioMins/30)*15));
  // Water (10)
  const waterData = getWaterData(date);
  score += Math.min(10, Math.round((waterData.total/WATER_GOAL)*10));
  // Sleep (10)
  const sleepData = get('sleep_'+date);
  if(sleepData) score += Math.min(10, Math.round((sleepData.hours/8)*10));
  // Supplements (15)
  score += Math.round(getSuppCompletion(date) * 0.15);
  return Math.min(100, score);
}

function updateDailyScore() {
  const score = getDailyScore(today());
  document.getElementById('topbarScore').textContent = 'Score: ' + score;
  // Update score ring
  const ringEl = document.getElementById('dashScoreRing');
  if(ringEl) {
    const offset = 314 - (314 * score / 100);
    ringEl.style.strokeDashoffset = offset;
  }
  if(document.getElementById('dashScoreNum')) document.getElementById('dashScoreNum').textContent = score;
  // Score breakdown
  const dietScore = Math.round(getDietCompletion(today()) * 0.30);
  const gymLog = get('gym_log') || [];
  const gymEntry = gymLog.find(g => g.date === today());
  const gymScore = gymEntry ? (gymEntry.type !== 'rest' ? 20 : 10) : 0;
  const cardioMins = getCardioMinutes(today());
  const cardioScore = Math.min(15, Math.round((cardioMins/30)*15));
  const waterScore = Math.min(10, Math.round((getWaterData(today()).total/WATER_GOAL)*10));
  const sleepD = get('sleep_'+today());
  const sleepScore = sleepD ? Math.min(10, Math.round((sleepD.hours/8)*10)) : 0;
  const suppScore = Math.round(getSuppCompletion(today()) * 0.15);
  ['diet','gym','cardio','water','sleep','supps'].forEach((k,i) => {
    const scores = [dietScore, gymScore, cardioScore, waterScore, sleepScore, suppScore];
    const maxes = [30,20,15,10,10,15];
    const el = document.getElementById('sd-'+k);
    const elv = document.getElementById('sv-'+k);
    if(el) el.style.width = (scores[i]/maxes[i]*100) + '%';
    if(elv) elv.textContent = `${scores[i]}/${maxes[i]}`;
  });
}

// ============================================================
// STREAKS
// ============================================================
const STREAK_TYPES = [
  { id:'diet', name:'Diet Streak', icon:'🥗' },
  { id:'gym', name:'Gym Streak', icon:'💪' },
  { id:'water', name:'Water Streak', icon:'💧' },
  { id:'cardio', name:'Cardio Streak', icon:'🏃' },
  { id:'supplements', name:'Supplement Streak', icon:'💊' },
  { id:'perfect', name:'Perfect Day Streak', icon:'⭐' },
];

function isStreakDay(type, date) {
  switch(type) {
    case 'diet': return getDietCompletion(date) >= 80;
    case 'gym': { const g=get('gym_log')||[]; const e=g.find(x=>x.date===date); return e&&e.type!=='rest'; }
    case 'water': return getWaterData(date).total >= WATER_GOAL * 0.8;
    case 'cardio': return getCardioMinutes(date) >= 20;
    case 'supplements': return getSuppCompletion(date) >= 75;
    case 'perfect': return getDailyScore(date) >= 80;
    default: return false;
  }
}

function calcStreak(type) {
  let streak = 0, current = new Date();
  current.setDate(current.getDate() - 1); // start from yesterday
  while(true) {
    if(isStreakDay(type, toKey(current))) { streak++; current.setDate(current.getDate()-1); }
    else break;
    if(streak > 366) break;
  }
  // Include today if it's a streak day
  if(isStreakDay(type, today())) streak++;
  return streak;
}

function calcLongestStreak(type) {
  const existing = get(`streak_best_${type}`) || 0;
  const current = calcStreak(type);
  const best = Math.max(existing, current);
  set(`streak_best_${type}`, best);
  return best;
}

function updateStreaks() {
  // Save current streaks
  STREAK_TYPES.forEach(st => {
    const cur = calcStreak(st.id);
    set('streak_cur_'+st.id, cur);
    const best = calcLongestStreak(st.id);
    set('streak_best_'+st.id, best);
  });
}

function renderStreaks() {
  updateStreaks();
  const html = `
    <div class="streaks-grid">
      ${STREAK_TYPES.map(st => {
        const cur = calcStreak(st.id);
        const best = calcLongestStreak(st.id);
        return `<div class="streak-card ${cur>0?'active':''}">
          <div class="streak-icon">${st.icon}</div>
          <div class="streak-name">${st.name}</div>
          <div class="streak-count">${cur}</div>
          <div class="streak-best">Best: ${best} days</div>
        </div>`;
      }).join('')}
    </div>
    <div style="margin-top:24px">
      <div class="analytics-card" style="background:var(--card);border:1px solid var(--border);border-radius:var(--radius);padding:20px">
        <h4 style="font-size:12px;color:var(--text2);margin-bottom:12px">STREAK SUMMARY</h4>
        <div style="display:grid;grid-template-columns:repeat(2,1fr);gap:12px">
          <div style="padding:12px;background:var(--bg3);border-radius:var(--radius-sm)"><div style="font-size:10px;color:var(--text3)">LONGEST EVER STREAK</div><div style="font-size:24px;font-weight:900;color:var(--orange);font-family:var(--mono)">${Math.max(...STREAK_TYPES.map(st=>calcLongestStreak(st.id)))} days</div></div>
          <div style="padding:12px;background:var(--bg3);border-radius:var(--radius-sm)"><div style="font-size:10px;color:var(--text3)">ACTIVE STREAKS</div><div style="font-size:24px;font-weight:900;color:var(--accent);font-family:var(--mono)">${STREAK_TYPES.filter(st=>calcStreak(st.id)>0).length}</div></div>
        </div>
      </div>
    </div>
  `;
  document.getElementById('streaksPanel').innerHTML = html;
}

// ============================================================
// ACHIEVEMENTS
// ============================================================
const ACHIEVEMENTS = [
  { id:'first_day', name:'First Step', desc:'Log your first day', icon:'🌟', check: () => checkFirstDay() },
  { id:'streak_7', name:'7-Day Warrior', desc:'Maintain a 7-day streak', icon:'🔥', check: () => STREAK_TYPES.some(st => calcStreak(st.id) >= 7) },
  { id:'streak_30', name:'30-Day Legend', desc:'Maintain a 30-day streak', icon:'🏆', check: () => STREAK_TYPES.some(st => calcStreak(st.id) >= 30) },
  { id:'lose_1kg', name:'1kg Down', desc:'Lose 1kg from starting weight', icon:'⚖️', check: () => checkWeightLoss(1) },
  { id:'lose_5kg', name:'5kg Milestone', desc:'Lose 5kg from starting weight', icon:'💪', check: () => checkWeightLoss(5) },
  { id:'lose_10kg', name:'10kg Champion', desc:'Lose 10kg from starting weight', icon:'🎯', check: () => checkWeightLoss(10) },
  { id:'first_pr', name:'First PR', desc:'Log your first Personal Record', icon:'💥', check: () => (get('pr_log')||[]).length >= 1 },
  { id:'pr_10', name:'PR Hunter', desc:'Log 10 PRs', icon:'🎯', check: () => (get('pr_log')||[]).length >= 10 },
  { id:'pr_25', name:'PR Machine', desc:'Log 25 PRs', icon:'🦾', check: () => (get('pr_log')||[]).length >= 25 },
  { id:'pr_50', name:'PR Legend', desc:'Log 50 PRs', icon:'🏅', check: () => (get('pr_log')||[]).length >= 50 },
  { id:'gym_100', name:'100 Sessions', desc:'Complete 100 gym sessions', icon:'🏋️', check: () => (get('gym_log')||[]).filter(g=>g.type!=='rest').length >= 100 },
  { id:'perfect_week', name:'Perfect Week', desc:'Score 80+ every day for a week', icon:'⭐', check: () => checkPerfectWeek() },
  { id:'perfect_month', name:'Perfect Month', desc:'Average score 80+ for a month', icon:'👑', check: () => checkPerfectMonth() },
];

function checkFirstDay() {
  return Object.keys(localStorage).some(k => k.startsWith('dos_diet_') || k.startsWith('dos_gym_log') || k.startsWith('dos_water_'));
}

function checkWeightLoss(kg) {
  const entries = (get('weekly_entries')||[]).sort((a,b)=>a.date.localeCompare(b.date));
  if(entries.length < 2) return false;
  const start = entries[0].weight, current = entries[entries.length-1].weight;
  return (start - current) >= kg;
}

function checkPerfectWeek() {
  const d = new Date();
  for(let i=0;i<7;i++) { const dd=new Date(d); dd.setDate(d.getDate()-i); if(getDailyScore(toKey(dd)) < 80) return false; }
  return true;
}

function checkPerfectMonth() {
  const mn = new Date(); const days = new Date(mn.getFullYear(),mn.getMonth()+1,0).getDate();
  let sum=0;
  for(let i=1;i<=days;i++) sum+=getDailyScore(toKey(new Date(mn.getFullYear(),mn.getMonth(),i)));
  return (sum/days) >= 80;
}

function updateAchievements() {
  const unlocked = get('achievements_unlocked') || {};
  ACHIEVEMENTS.forEach(a => {
    if(!unlocked[a.id] && a.check()) {
      unlocked[a.id] = today();
      showToast(`🎖️ Achievement Unlocked: ${a.name}!`);
    }
  });
  set('achievements_unlocked', unlocked);
}

function renderAchievements() {
  updateAchievements();
  const unlocked = get('achievements_unlocked') || {};
  document.getElementById('achievementsPanel').innerHTML = `
    <div style="display:flex;gap:12px;margin-bottom:20px">
      <div class="ds-card"><span>Unlocked</span><strong>${Object.keys(unlocked).length}</strong></div>
      <div class="ds-card"><span>Total</span><strong>${ACHIEVEMENTS.length}</strong></div>
      <div class="ds-card"><span>Progress</span><strong>${Math.round(Object.keys(unlocked).length/ACHIEVEMENTS.length*100)}%</strong></div>
    </div>
    <div class="achievements-grid">
      ${ACHIEVEMENTS.map(a => `
        <div class="achievement-card ${unlocked[a.id]?'unlocked':'locked'}">
          <div class="ach-icon">${a.icon}</div>
          <div class="ach-name">${a.name}</div>
          <div class="ach-desc">${a.desc}</div>
          ${unlocked[a.id]?`<div class="ach-date">✓ ${fmt(unlocked[a.id])}</div>`:'<div style="font-size:10px;color:var(--text3);margin-top:6px">🔒 Locked</div>'}
        </div>
      `).join('')}
    </div>
  `;
}

// ============================================================
// CALENDAR
// ============================================================
let calYear = new Date().getFullYear();
let calMonth = new Date().getMonth();

function initCalendar() { renderCalendar(); }
function calPrev() { calMonth--; if(calMonth<0){calMonth=11;calYear--;} renderCalendar(); }
function calNext() { calMonth++; if(calMonth>11){calMonth=0;calYear++;} renderCalendar(); }
function calToday() { calYear=new Date().getFullYear(); calMonth=new Date().getMonth(); renderCalendar(); }

function renderCalendar() {
  document.getElementById('calTitle').textContent = `${monthNames[calMonth]} ${calYear}`;
  const firstDay = new Date(calYear, calMonth, 1).getDay();
  const daysInMonth = new Date(calYear, calMonth+1, 0).getDate();
  const prevDays = new Date(calYear, calMonth, 0).getDate();
  const todayStr = today();
  let html = dayNames.map(d=>`<div class="cal-header">${d}</div>`).join('');
  // Previous month
  for(let i=firstDay-1;i>=0;i--) {
    html += `<div class="cal-day other-month"><span class="cal-day-num">${prevDays-i}</span></div>`;
  }
  // Current month
  for(let d=1;d<=daysInMonth;d++) {
    const dateStr = `${calYear}-${String(calMonth+1).padStart(2,'0')}-${String(d).padStart(2,'0')}`;
    const score = getDailyScore(dateStr);
    const isToday = dateStr === todayStr;
    const hasData = score > 0;
    html += `<div class="cal-day ${isToday?'today':''} ${hasData?'has-data':''}" onclick="showCalDay('${dateStr}')">
      <span class="cal-day-num">${d}</span>
      ${hasData?`<span class="cal-day-score">${score}</span>`:''}
    </div>`;
  }
  // Next month
  const cellsUsed = firstDay + daysInMonth;
  const remaining = cellsUsed % 7 === 0 ? 0 : 7 - (cellsUsed % 7);
  for(let d=1;d<=remaining;d++) {
    html += `<div class="cal-day other-month"><span class="cal-day-num">${d}</span></div>`;
  }
  document.getElementById('calGrid').innerHTML = html;
  document.getElementById('calDayDetail').classList.add('hidden');
}

function showCalDay(dateStr) {
  const score = getDailyScore(dateStr);
  const diet = getDietCompletion(dateStr);
  const water = getWaterData(dateStr).total;
  const gymLog = get('gym_log') || [];
  const gym = gymLog.find(g => g.date === dateStr);
  const cardioMins = getCardioMinutes(dateStr);
  const sleep = get('sleep_'+dateStr);
  const supp = getSuppCompletion(dateStr);
  const el = document.getElementById('calDayDetail');
  el.classList.remove('hidden');
  el.innerHTML = `
    <h3 style="margin-bottom:12px">${fmt(dateStr)}</h3>
    <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:12px">
      <div style="background:var(--bg3);border-radius:8px;padding:12px;text-align:center"><div style="font-size:10px;color:var(--text3)">SCORE</div><div style="font-size:28px;font-weight:900;color:var(--accent);font-family:var(--mono)">${score}</div></div>
      <div style="background:var(--bg3);border-radius:8px;padding:12px;text-align:center"><div style="font-size:10px;color:var(--text3)">DIET</div><div style="font-size:22px;font-weight:800;color:var(--text);font-family:var(--mono)">${diet}%</div></div>
      <div style="background:var(--bg3);border-radius:8px;padding:12px;text-align:center"><div style="font-size:10px;color:var(--text3)">WATER</div><div style="font-size:22px;font-weight:800;color:var(--blue);font-family:var(--mono)">${(water/1000).toFixed(1)}L</div></div>
      <div style="background:var(--bg3);border-radius:8px;padding:12px;text-align:center"><div style="font-size:10px;color:var(--text3)">GYM</div><div style="font-size:14px;font-weight:600">${gym?(gym.type==='rest'?'Rest':`${gym.type} · ${(gym.bodyParts||[]).join(', ')}`):'—'}</div></div>
      <div style="background:var(--bg3);border-radius:8px;padding:12px;text-align:center"><div style="font-size:10px;color:var(--text3)">CARDIO</div><div style="font-size:22px;font-weight:800;color:var(--orange);font-family:var(--mono)">${cardioMins}m</div></div>
      <div style="background:var(--bg3);border-radius:8px;padding:12px;text-align:center"><div style="font-size:10px;color:var(--text3)">SUPPS</div><div style="font-size:22px;font-weight:800;color:var(--purple);font-family:var(--mono)">${supp}%</div></div>
    </div>
    ${sleep?`<div style="margin-top:12px;padding:12px;background:var(--bg3);border-radius:8px"><span style="font-size:10px;color:var(--text3)">SLEEP</span> <strong style="color:var(--purple)">${sleep.hours}h</strong> · ${sleep.bed} → ${sleep.wake}</div>`:''}
  `;
}

// ============================================================
// DASHBOARD
// ============================================================
function renderDashboard() {
  updateDailyScore();
  // Quick stats
  const dietPct = getDietCompletion(today());
  document.getElementById('dd-diet').textContent = dietPct + '%';
  setBar('db-diet', dietPct);
  const waterD = getWaterData(today());
  document.getElementById('dd-water').textContent = `${(waterD.total/1000).toFixed(1)} / 4L`;
  setBar('db-water', (waterD.total/WATER_GOAL)*100);
  const gymLog = get('gym_log') || [];
  const gymEntry = gymLog.find(g => g.date === today());
  document.getElementById('dd-gym').textContent = gymEntry ? (gymEntry.type==='rest'?'Rest Day':`${(gymEntry.bodyParts||[]).join(' + ')||'Workout'}`) : 'Not logged';
  const cardioMins = getCardioMinutes(today());
  document.getElementById('dd-cardio').textContent = cardioMins + ' min';
  // Streaks panel
  updateStreaks();
  document.getElementById('streaksDash').innerHTML = STREAK_TYPES.map(st => {
    const cur = calcStreak(st.id);
    return `<div style="display:flex;align-items:center;gap:12px;padding:8px 0;border-bottom:1px solid var(--border)">
      <span style="font-size:18px">${st.icon}</span>
      <span style="flex:1;font-size:13px;color:var(--text2)">${st.name}</span>
      <span style="font-size:20px;font-weight:800;color:${cur>0?'var(--orange)':'var(--text3)'};font-family:var(--mono)">${cur}</span>
    </div>`;
  }).join('');
  // Weekly overview
  const d = new Date();
  let weekHtml = '';
  for(let i=6;i>=0;i--) {
    const dd = new Date(d); dd.setDate(d.getDate()-i);
    const k = toKey(dd);
    const score = getDailyScore(k);
    const color = score >= 80 ? 'var(--accent)' : score >= 50 ? 'var(--yellow)' : score > 0 ? 'var(--orange)' : 'var(--text3)';
    weekHtml += `<div class="week-day-row">
      <span class="wdr-day">${dayNames[dd.getDay()]}</span>
      <span class="wdr-score" style="color:${color}">${score}</span>
      <div class="wdr-bar"><div class="wdr-fill" style="width:${score}%;background:${color}"></div></div>
    </div>`;
  }
  document.getElementById('weeklyOverview').innerHTML = weekHtml;
}

// ============================================================
// BACKUP & RESTORE
// ============================================================
function exportData() {
  const data = {};
  for(let i=0;i<localStorage.length;i++) {
    const k = localStorage.key(i);
    if(k.startsWith('dos_')) data[k] = localStorage.getItem(k);
  }
  const blob = new Blob([JSON.stringify(data, null, 2)], { type:'application/json' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url; a.download = `dietos-backup-${today()}.json`;
  a.click(); URL.revokeObjectURL(url);
  showToast('Backup downloaded!');
}

function importData() {
  const file = document.getElementById('importFile').files[0];
  if(!file) { showToast('Select a backup file'); return; }
  const reader = new FileReader();
  reader.onload = e => {
    try {
      const data = JSON.parse(e.target.result);
      if(!confirm('This will overwrite all current data. Continue?')) return;
      Object.keys(data).forEach(k => localStorage.setItem(k, data[k]));
      showToast('Data restored!');
      renderDashboard();
    } catch(err) { showToast('Invalid backup file'); }
  };
  reader.readAsText(file);
}

function clearAllData() {
  if(!confirm('DELETE ALL DATA? This cannot be undone!')) return;
  if(!confirm('Are you absolutely sure?')) return;
  Object.keys(localStorage).filter(k=>k.startsWith('dos_')).forEach(k=>localStorage.removeItem(k));
  showToast('All data cleared');
  renderDashboard();
}

function renderBackup() {
  let totalSize = 0;
  let itemCount = 0;
  for(let i=0;i<localStorage.length;i++) {
    const k = localStorage.key(i);
    if(k.startsWith('dos_')) { totalSize += (localStorage.getItem(k)||'').length; itemCount++; }
  }
  document.getElementById('storageInfo').innerHTML = `
    <div class="storage-stat"><span>Total items</span><span>${itemCount}</span></div>
    <div class="storage-stat"><span>Data size</span><span>${(totalSize/1024).toFixed(1)} KB</span></div>
    <div class="storage-stat"><span>Last backup</span><span>Not tracked</span></div>
  `;
}

// ============================================================
// TOAST
// ============================================================
let toastTimer;
function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.remove('hidden');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => t.classList.add('hidden'), 3000);
}

// ============================================================
// AUTO-UPDATES
// ============================================================
// Update topbar date every minute
setInterval(() => {
  document.getElementById('todayDate').textContent = new Date().toLocaleDateString('en-IN', { weekday:'long', day:'numeric', month:'long', year:'numeric' });
}, 60000);

// Check if already logged in
window.addEventListener('DOMContentLoaded', () => {
  // Auto-init if re-loaded while logged in (since no sessions persist, always show login)
});

console.log('%cDietOS Loaded ⚡', 'color:#00e5a0;font-size:18px;font-weight:900');
