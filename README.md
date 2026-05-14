<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ExamMaster India – Free Mock Tests for All Exams</title>
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@400;600;700;800&family=Noto+Sans:wght@300;400;500;600&family=Noto+Sans+Telugu&family=Noto+Sans+Kannada&display=swap" rel="stylesheet">
<style>
:root {
  --saffron: #FF6B00;
  --saffron-light: #FF8C38;
  --green: #138808;
  --green-light: #1aab0a;
  --navy: #000080;
  --navy-light: #1a1aad;
  --white: #FFFFFF;
  --cream: #FFF8F0;
  --gold: #FFD700;
  --text-dark: #1a1a2e;
  --text-mid: #444466;
  --text-light: #888899;
  --surface: #FFFFFF;
  --surface2: #F7F3FF;
  --border: #E8E0FF;
  --shadow: 0 4px 24px rgba(0,0,0,0.10);
  --radius: 16px;
  --radius-sm: 8px;
}
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: 'Noto Sans', sans-serif; background: var(--cream); color: var(--text-dark); min-height: 100vh; }
/* ---- SCREENS ---- */
.screen { display: none; min-height: 100vh; }
.screen.active { display: block; }
/* ---- NAVBAR ---- */
.navbar {
  background: linear-gradient(135deg, var(--navy) 0%, var(--navy-light) 100%);
  padding: 12px 20px; display: flex; align-items: center; justify-content: space-between;
  position: sticky; top: 0; z-index: 100; box-shadow: 0 2px 16px rgba(0,0,80,0.25);
}
.navbar-brand { display: flex; align-items: center; gap: 10px; }
.navbar-logo { width: 40px; height: 40px; background: linear-gradient(135deg, var(--saffron), var(--gold)); border-radius: 10px; display: flex; align-items: center; justify-content: center; font-family: 'Baloo 2', cursive; font-weight: 800; color: white; font-size: 18px; }
.navbar-title { font-family: 'Baloo 2', cursive; font-weight: 800; font-size: 20px; color: white; line-height: 1; }
.navbar-sub { font-size: 11px; color: rgba(255,255,255,0.7); }
.navbar-actions { display: flex; gap: 10px; align-items: center; }
.btn { padding: 8px 18px; border-radius: 8px; border: none; cursor: pointer; font-family: 'Noto Sans', sans-serif; font-weight: 600; font-size: 14px; transition: all 0.2s; }
.btn-outline { background: transparent; border: 2px solid rgba(255,255,255,0.5); color: white; }
.btn-outline:hover { background: rgba(255,255,255,0.1); border-color: white; }
.btn-saffron { background: linear-gradient(135deg, var(--saffron), var(--saffron-light)); color: white; box-shadow: 0 3px 12px rgba(255,107,0,0.4); }
.btn-saffron:hover { transform: translateY(-1px); box-shadow: 0 5px 18px rgba(255,107,0,0.5); }
.btn-green { background: linear-gradient(135deg, var(--green), var(--green-light)); color: white; }
.btn-navy { background: linear-gradient(135deg, var(--navy), var(--navy-light)); color: white; }
.btn-danger { background: linear-gradient(135deg, #e53935, #ef5350); color: white; }
.btn-sm { padding: 5px 12px; font-size: 12px; }
.btn-lg { padding: 14px 32px; font-size: 16px; border-radius: 12px; }
.btn-full { width: 100%; }
/* ---- HERO ---- */
.hero {
  background: linear-gradient(160deg, var(--navy) 0%, #1a1a6e 40%, #0d006b 100%);
  padding: 60px 20px 80px; text-align: center; position: relative; overflow: hidden;
}
.hero::before { content: ''; position: absolute; top: -50%; left: -50%; width: 200%; height: 200%; background: radial-gradient(circle at 30% 50%, rgba(255,107,0,0.15), transparent 50%), radial-gradient(circle at 70% 30%, rgba(255,215,0,0.1), transparent 40%); pointer-events: none; }
.hero-flag-bar { height: 5px; background: linear-gradient(to right, var(--saffron) 33.3%, white 33.3%, white 66.6%, var(--green) 66.6%); margin-bottom: 40px; }
.hero h1 { font-family: 'Baloo 2', cursive; font-weight: 800; font-size: clamp(28px, 6vw, 52px); color: white; line-height: 1.15; margin-bottom: 16px; }
.hero h1 span { color: var(--gold); }
.hero p { color: rgba(255,255,255,0.8); font-size: 16px; max-width: 560px; margin: 0 auto 32px; line-height: 1.7; }
.hero-stats { display: flex; justify-content: center; gap: 32px; flex-wrap: wrap; margin-bottom: 36px; }
.hero-stat { text-align: center; }
.hero-stat-num { font-family: 'Baloo 2', cursive; font-weight: 800; font-size: 28px; color: var(--gold); }
.hero-stat-label { font-size: 12px; color: rgba(255,255,255,0.65); margin-top: 2px; }
.hero-btns { display: flex; gap: 14px; justify-content: center; flex-wrap: wrap; }
/* ---- SEARCH ---- */
.search-bar-wrap { padding: 24px 20px 0; max-width: 700px; margin: 0 auto; }
.search-bar { display: flex; gap: 10px; background: white; border-radius: 14px; padding: 8px 8px 8px 20px; box-shadow: var(--shadow); }
.search-bar input { flex: 1; border: none; outline: none; font-size: 15px; font-family: 'Noto Sans', sans-serif; color: var(--text-dark); background: transparent; }
.search-bar input::placeholder { color: var(--text-light); }
/* ---- CATEGORY TABS ---- */
.cat-tabs { display: flex; overflow-x: auto; gap: 10px; padding: 20px 20px 0; scrollbar-width: none; }
.cat-tabs::-webkit-scrollbar { display: none; }
.cat-tab { flex-shrink: 0; padding: 8px 18px; border-radius: 20px; border: 2px solid var(--border); background: white; cursor: pointer; font-weight: 600; font-size: 13px; color: var(--text-mid); transition: all 0.2s; white-space: nowrap; }
.cat-tab.active, .cat-tab:hover { background: var(--navy); color: white; border-color: var(--navy); }
/* ---- EXAM GRID ---- */
.section { padding: 24px 20px; max-width: 1100px; margin: 0 auto; }
.section-title { font-family: 'Baloo 2', cursive; font-weight: 700; font-size: 22px; color: var(--text-dark); margin-bottom: 16px; display: flex; align-items: center; gap: 10px; }
.section-title span { font-size: 13px; color: var(--text-light); font-family: 'Noto Sans', sans-serif; font-weight: 400; }
.exam-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); gap: 16px; }
.exam-card {
  background: white; border-radius: var(--radius); padding: 20px; cursor: pointer;
  border: 2px solid transparent; transition: all 0.25s; box-shadow: 0 2px 12px rgba(0,0,0,0.06);
  position: relative; overflow: hidden;
}
.exam-card::before { content: ''; position: absolute; top: 0; left: 0; right: 0; height: 4px; }
.exam-card.upsc::before { background: linear-gradient(to right, var(--saffron), var(--gold)); }
.exam-card.ssc::before { background: linear-gradient(to right, #3f51b5, #7986cb); }
.exam-card.bank::before { background: linear-gradient(to right, var(--green), #4caf50); }
.exam-card.railway::before { background: linear-gradient(to right, #e53935, #ef9a9a); }
.exam-card.defence::before { background: linear-gradient(to right, #37474f, #78909c); }
.exam-card.police::before { background: linear-gradient(to right, #1565c0, #42a5f5); }
.exam-card.engineering::before { background: linear-gradient(to right, #6a1b9a, #ab47bc); }
.exam-card.medical::before { background: linear-gradient(to right, #c62828, #ef5350); }
.exam-card.law::before { background: linear-gradient(to right, #4e342e, #a1887f); }
.exam-card.mba::before { background: linear-gradient(to right, #f57f17, #ffee58); }
.exam-card.teaching::before { background: linear-gradient(to right, #00695c, #4db6ac); }
.exam-card.state::before { background: linear-gradient(to right, #880e4f, #f48fb1); }
.exam-card:hover { transform: translateY(-3px); box-shadow: 0 8px 28px rgba(0,0,0,0.13); border-color: var(--saffron); }
.exam-card-icon { font-size: 32px; margin-bottom: 12px; }
.exam-card-title { font-family: 'Baloo 2', cursive; font-weight: 700; font-size: 15px; color: var(--text-dark); margin-bottom: 6px; }
.exam-card-meta { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 10px; }
.badge { display: inline-flex; align-items: center; gap: 4px; padding: 3px 8px; border-radius: 6px; font-size: 11px; font-weight: 600; }
.badge-free { background: #e8f5e9; color: var(--green); }
.badge-premium { background: #fff3e0; color: var(--saffron); }
.badge-questions { background: #e8eaf6; color: var(--navy); }
.badge-lang { background: #f3e5f5; color: #7b1fa2; }
.exam-card-desc { font-size: 12px; color: var(--text-light); line-height: 1.5; }
.lock-overlay { position: absolute; top: 12px; right: 12px; font-size: 16px; }
/* ---- MODAL ---- */
.modal-bg { position: fixed; inset: 0; background: rgba(0,0,0,0.55); z-index: 200; display: none; align-items: center; justify-content: center; padding: 20px; }
.modal-bg.open { display: flex; }
.modal { background: white; border-radius: 20px; width: 100%; max-width: 560px; max-height: 90vh; overflow-y: auto; box-shadow: 0 20px 60px rgba(0,0,0,0.3); }
.modal-header { padding: 24px 24px 0; display: flex; justify-content: space-between; align-items: flex-start; }
.modal-title { font-family: 'Baloo 2', cursive; font-weight: 700; font-size: 20px; }
.modal-close { background: #f5f5f5; border: none; border-radius: 8px; width: 32px; height: 32px; cursor: pointer; font-size: 18px; display: flex; align-items: center; justify-content: center; }
.modal-body { padding: 20px 24px 24px; }
/* ---- FORMS ---- */
.form-group { margin-bottom: 18px; }
.form-label { display: block; font-weight: 600; font-size: 13px; color: var(--text-mid); margin-bottom: 6px; }
.form-control { width: 100%; padding: 12px 14px; border: 2px solid var(--border); border-radius: 10px; font-size: 14px; font-family: 'Noto Sans', sans-serif; outline: none; transition: border-color 0.2s; background: white; }
.form-control:focus { border-color: var(--navy); }
select.form-control { cursor: pointer; }
.form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
/* ---- TABS ---- */
.tab-bar { display: flex; border-bottom: 2px solid var(--border); margin-bottom: 20px; }
.tab-btn { padding: 10px 18px; font-weight: 600; font-size: 14px; cursor: pointer; color: var(--text-light); border-bottom: 3px solid transparent; margin-bottom: -2px; transition: all 0.2s; background: none; border-top: none; border-left: none; border-right: none; }
.tab-btn.active { color: var(--navy); border-bottom-color: var(--navy); }
/* ---- MOCK TEST ---- */
.test-header { background: var(--navy); color: white; padding: 16px 20px; display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 12px; position: sticky; top: 0; z-index: 50; }
.test-title { font-family: 'Baloo 2', cursive; font-weight: 700; font-size: 18px; }
.test-meta { display: flex; gap: 20px; align-items: center; font-size: 14px; }
.timer { background: rgba(255,255,255,0.2); padding: 6px 14px; border-radius: 8px; font-weight: 700; font-size: 16px; font-family: monospace; }
.timer.warning { background: rgba(255,107,0,0.6); animation: pulse 1s infinite; }
@keyframes pulse { 0%,100% { opacity: 1; } 50% { opacity: 0.7; } }
.question-area { max-width: 800px; margin: 0 auto; padding: 24px 20px; }
.question-num { font-size: 13px; color: var(--text-light); margin-bottom: 8px; }
.question-text { font-size: 16px; font-weight: 500; line-height: 1.7; color: var(--text-dark); margin-bottom: 24px; background: white; padding: 20px; border-radius: 14px; box-shadow: 0 2px 10px rgba(0,0,0,0.06); border-left: 4px solid var(--saffron); }
.options-list { display: flex; flex-direction: column; gap: 12px; margin-bottom: 24px; }
.option-item {
  display: flex; align-items: center; gap: 14px; padding: 14px 18px;
  border: 2px solid var(--border); border-radius: 12px; cursor: pointer;
  transition: all 0.2s; background: white; font-size: 15px;
}
.option-item:hover { border-color: var(--navy); background: var(--surface2); }
.option-item.selected { border-color: var(--navy); background: #e8eaf6; }
.option-item.correct { border-color: var(--green); background: #e8f5e9; }
.option-item.wrong { border-color: #e53935; background: #ffebee; }
.option-letter { width: 32px; height: 32px; border-radius: 50%; background: #f0f0f0; display: flex; align-items: center; justify-content: center; font-weight: 700; font-size: 14px; flex-shrink: 0; }
.option-item.selected .option-letter { background: var(--navy); color: white; }
.option-item.correct .option-letter { background: var(--green); color: white; }
.option-item.wrong .option-letter { background: #e53935; color: white; }
.explanation { background: #fff8e1; border: 2px solid var(--gold); border-radius: 12px; padding: 16px; margin-top: 16px; font-size: 14px; line-height: 1.7; display: none; }
.explanation.visible { display: block; }
.explanation strong { color: var(--saffron); }
.test-nav { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 12px; }
/* ---- QUESTION PALETTE ---- */
.palette-wrap { background: white; border-radius: 14px; padding: 16px; box-shadow: var(--shadow); margin-bottom: 24px; }
.palette-title { font-weight: 700; font-size: 14px; margin-bottom: 12px; color: var(--text-mid); }
.palette-grid { display: flex; flex-wrap: wrap; gap: 8px; }
.palette-num { width: 36px; height: 36px; border-radius: 8px; display: flex; align-items: center; justify-content: center; font-size: 13px; font-weight: 600; cursor: pointer; border: 2px solid transparent; transition: all 0.15s; }
.palette-num.unanswered { background: #f5f5f5; color: var(--text-mid); border-color: #ddd; }
.palette-num.answered { background: var(--green); color: white; }
.palette-num.current { border-color: var(--navy); box-shadow: 0 0 0 2px rgba(0,0,128,0.3); }
.palette-num.marked { background: #ff9800; color: white; }
/* ---- RESULTS ---- */
.result-card { background: white; border-radius: 20px; padding: 32px; text-align: center; max-width: 500px; margin: 40px auto; box-shadow: var(--shadow); }
.result-score { font-family: 'Baloo 2', cursive; font-size: 72px; font-weight: 800; line-height: 1; }
.result-score.excellent { color: var(--green); }
.result-score.good { color: var(--saffron); }
.result-score.poor { color: #e53935; }
.result-label { font-size: 20px; font-weight: 600; margin-bottom: 24px; color: var(--text-mid); }
.result-stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; margin-bottom: 24px; }
.result-stat { background: var(--surface2); border-radius: 12px; padding: 14px; }
.result-stat-num { font-family: 'Baloo 2', cursive; font-size: 24px; font-weight: 700; }
.result-stat-label { font-size: 12px; color: var(--text-light); margin-top: 4px; }
/* ---- PAYMENT SCREEN ---- */
.payment-card { background: white; border-radius: 20px; padding: 28px; max-width: 500px; margin: 24px auto; box-shadow: var(--shadow); }
.price-tag { text-align: center; padding: 24px 0; }
.price-old { font-size: 16px; color: var(--text-light); text-decoration: line-through; margin-bottom: 4px; }
.price-new { font-family: 'Baloo 2', cursive; font-size: 48px; font-weight: 800; color: var(--saffron); line-height: 1; }
.price-note { font-size: 13px; color: var(--green); font-weight: 600; margin-top: 6px; }
.features-list { list-style: none; margin: 20px 0; }
.features-list li { padding: 8px 0; border-bottom: 1px solid var(--border); font-size: 14px; display: flex; align-items: center; gap: 10px; }
.features-list li:last-child { border-bottom: none; }
.features-list li::before { content: '✓'; color: var(--green); font-weight: 700; }
/* ---- PHOTO SCANNER ---- */
.upload-zone { border: 2px dashed var(--border); border-radius: 14px; padding: 32px; text-align: center; cursor: pointer; transition: all 0.2s; background: var(--surface2); }
.upload-zone:hover { border-color: var(--saffron); background: #fff8f2; }
.upload-zone-icon { font-size: 48px; margin-bottom: 12px; }
.upload-zone-text { font-weight: 600; color: var(--text-mid); margin-bottom: 6px; }
.upload-zone-sub { font-size: 13px; color: var(--text-light); }
.uploaded-preview { margin-top: 16px; }
.uploaded-preview img { max-width: 100%; border-radius: 10px; border: 2px solid var(--border); max-height: 200px; object-fit: contain; }
/* ---- ADMIN PANEL ---- */
.admin-sidebar { background: var(--navy); color: white; width: 220px; min-height: 100vh; padding: 24px 0; position: fixed; top: 0; left: 0; z-index: 100; transform: translateX(-100%); transition: transform 0.3s; }
.admin-sidebar.open { transform: translateX(0); }
.admin-sidebar-title { padding: 0 20px 24px; font-family: 'Baloo 2', cursive; font-weight: 800; font-size: 18px; border-bottom: 1px solid rgba(255,255,255,0.15); }
.admin-nav-item { padding: 12px 20px; display: flex; align-items: center; gap: 12px; cursor: pointer; font-size: 14px; font-weight: 500; transition: background 0.2s; }
.admin-nav-item:hover, .admin-nav-item.active { background: rgba(255,255,255,0.1); }
.admin-main { margin-left: 0; padding: 20px; transition: margin 0.3s; }
.admin-main.shifted { margin-left: 220px; }
.admin-topbar { background: white; padding: 16px 20px; display: flex; align-items: center; gap: 14px; box-shadow: 0 2px 10px rgba(0,0,0,0.08); margin-bottom: 24px; border-radius: 12px; }
.admin-topbar-title { font-family: 'Baloo 2', cursive; font-weight: 700; font-size: 20px; }
.stats-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(180px, 1fr)); gap: 16px; margin-bottom: 24px; }
.stat-box { background: white; border-radius: 14px; padding: 20px; box-shadow: 0 2px 12px rgba(0,0,0,0.06); border-left: 4px solid; }
.stat-box.saffron { border-left-color: var(--saffron); }
.stat-box.green { border-left-color: var(--green); }
.stat-box.navy { border-left-color: var(--navy); }
.stat-box.red { border-left-color: #e53935; }
.stat-box-num { font-family: 'Baloo 2', cursive; font-size: 32px; font-weight: 800; }
.stat-box-label { font-size: 13px; color: var(--text-light); margin-top: 4px; }
/* ---- TABLE ---- */
.data-table { background: white; border-radius: 14px; overflow: hidden; box-shadow: 0 2px 12px rgba(0,0,0,0.06); }
.data-table table { width: 100%; border-collapse: collapse; }
.data-table th { background: var(--surface2); padding: 12px 16px; text-align: left; font-size: 13px; font-weight: 600; color: var(--text-mid); }
.data-table td { padding: 12px 16px; border-top: 1px solid var(--border); font-size: 14px; }
.data-table tr:hover td { background: #fafafa; }
.status-badge { padding: 4px 10px; border-radius: 6px; font-size: 12px; font-weight: 600; }
.status-pending { background: #fff3e0; color: #e65100; }
.status-approved { background: #e8f5e9; color: #1b5e20; }
.status-rejected { background: #ffebee; color: #b71c1c; }
/* ---- ANTI CHEAT ---- */
.cheating-alert { background: #ffebee; border: 2px solid #e53935; border-radius: 14px; padding: 20px; text-align: center; margin: 20px; display: none; }
.cheating-alert h3 { color: #e53935; font-family: 'Baloo 2', cursive; font-size: 20px; margin-bottom: 8px; }
/* ---- LANGUAGE SWITCHER ---- */
.lang-switcher { display: flex; gap: 6px; flex-wrap: wrap; }
.lang-btn { padding: 6px 12px; border-radius: 6px; font-size: 12px; font-weight: 600; cursor: pointer; border: 2px solid var(--border); background: white; color: var(--text-mid); transition: all 0.2s; }
.lang-btn.active { background: var(--navy); color: white; border-color: var(--navy); }
/* ---- TOAST ---- */
.toast { position: fixed; bottom: 24px; left: 50%; transform: translateX(-50%); background: #333; color: white; padding: 12px 24px; border-radius: 12px; font-size: 14px; font-weight: 500; z-index: 999; opacity: 0; transition: opacity 0.3s; pointer-events: none; }
.toast.show { opacity: 1; }
/* ---- MISC ---- */
.divider { height: 1px; background: var(--border); margin: 20px 0; }
.flex-center { display: flex; align-items: center; justify-content: center; }
.gap-10 { gap: 10px; }
.text-center { text-align: center; }
.text-saffron { color: var(--saffron); }
.text-green { color: var(--green); }
.text-navy { color: var(--navy); }
.mb-12 { margin-bottom: 12px; }
.mb-20 { margin-bottom: 20px; }
.loading { text-align: center; padding: 40px; color: var(--text-light); font-size: 20px; }
.hamburger { background: none; border: none; color: white; font-size: 22px; cursor: pointer; padding: 4px; }
.progress-bar-wrap { background: rgba(255,255,255,0.2); border-radius: 10px; height: 8px; overflow: hidden; margin-top: 8px; }
.progress-bar-fill { height: 100%; border-radius: 10px; background: var(--gold); transition: width 0.3s; }
.profile-pic-wrap { text-align: center; margin-bottom: 20px; }
.profile-pic { width: 80px; height: 80px; border-radius: 50%; background: linear-gradient(135deg, var(--saffron), var(--gold)); display: flex; align-items: center; justify-content: center; font-family: 'Baloo 2', cursive; font-weight: 800; font-size: 32px; color: white; margin: 0 auto; }
.info-box { background: var(--surface2); border-radius: 10px; padding: 14px; font-size: 13px; line-height: 1.7; color: var(--text-mid); border-left: 4px solid var(--navy); margin-bottom: 16px; }
@media (max-width: 600px) {
  .form-row { grid-template-columns: 1fr; }
  .hero-stats { gap: 20px; }
  .result-stats { grid-template-columns: repeat(3, 1fr); }
  .exam-grid { grid-template-columns: 1fr 1fr; }
  .navbar-title { font-size: 16px; }
}
</style>
</head>
<body>

<!-- TOAST -->
<div class="toast" id="toast"></div>

<!-- CHEATING ALERT -->
<div class="cheating-alert" id="cheatAlert">
  <h3>⚠️ Warning: Tab Switch Detected!</h3>
  <p>Switching tabs or windows during a test is not allowed. This incident has been logged. Multiple violations may result in test termination.</p>
  <button class="btn btn-danger" onclick="dismissCheatAlert()" style="margin-top:12px;">Acknowledge</button>
</div>

<!-- ========== SCREEN: HOME ========== -->
<div class="screen active" id="screen-home">
  <nav class="navbar">
    <div class="navbar-brand">
      <div class="navbar-logo">EM</div>
      <div>
        <div class="navbar-title">ExamMaster India</div>
        <div class="navbar-sub">Free Mock Tests for All Exams</div>
      </div>
    </div>
    <div class="navbar-actions">
      <button class="btn btn-outline btn-sm" onclick="showScreen('screen-login')">Login</button>
      <button class="btn btn-saffron btn-sm" onclick="showScreen('screen-register')">Register Free</button>
    </div>
  </nav>

  <div class="hero">
    <div class="hero-flag-bar"></div>
    <h1>India's Largest<br><span>Free Mock Test Platform</span></h1>
    <p>Practice 3000+ questions for every major Indian competitive exam. Previous year papers, expected questions & full-length mock tests — all in one place.</p>
    <div class="hero-stats">
      <div class="hero-stat"><div class="hero-stat-num">200+</div><div class="hero-stat-label">Exam Categories</div></div>
      <div class="hero-stat"><div class="hero-stat-num">3000+</div><div class="hero-stat-label">Questions Per Exam</div></div>
      <div class="hero-stat"><div class="hero-stat-label">10L+</div><div class="hero-stat-label">Registered Users</div></div>
      <div class="hero-stat"><div class="hero-stat-num">3</div><div class="hero-stat-label">Languages (Eng/Hindi/Regional)</div></div>
    </div>
    <div class="hero-btns">
      <button class="btn btn-saffron btn-lg" onclick="showScreen('screen-register')">Start Free Practice →</button>
      <button class="btn btn-outline btn-lg" onclick="showScreen('screen-exams')">Browse Exams</button>
    </div>
  </div>

  <!-- Search -->
  <div class="search-bar-wrap">
    <div class="search-bar">
      <input type="text" id="homeSearch" placeholder="Search exams — UPSC, NEET, SSC, EAMCET, Police..." oninput="filterExams(this.value)">
      <button class="btn btn-navy" onclick="filterExams(document.getElementById('homeSearch').value)">Search</button>
    </div>
  </div>

  <!-- Category Tabs -->
  <div class="cat-tabs" id="catTabs"></div>

  <!-- Exam Grid -->
  <div class="section" id="examGridSection"></div>

  <!-- CTA Banner -->
  <div style="background:linear-gradient(135deg,#FF6B00,#FF8C38);margin:24px 20px;border-radius:20px;padding:32px;text-align:center;color:white;">
    <div style="font-family:'Baloo 2',cursive;font-weight:800;font-size:24px;margin-bottom:8px;">Unlock All Premium Questions</div>
    <div style="margin-bottom:20px;opacity:0.9;">Access 3000+ questions per exam + All India Ranking + Detailed Analytics — Lifetime at just ₹2,000</div>
    <button class="btn btn-lg" style="background:white;color:var(--saffron);" onclick="showPaymentScreen()">Get Lifetime Access – ₹2,000</button>
  </div>
</div>

<!-- ========== SCREEN: EXAMS ========== -->
<div class="screen" id="screen-exams">
  <nav class="navbar">
    <div class="navbar-brand">
      <button class="hamburger" onclick="goHome()">←</button>
      <div style="font-family:'Baloo 2',cursive;font-weight:700;font-size:18px;color:white;">All Exams</div>
    </div>
    <div class="navbar-actions">
      <div class="lang-switcher" id="langSwitcher">
        <button class="lang-btn active" onclick="switchLang('en',this)">English</button>
        <button class="lang-btn" onclick="switchLang('hi',this)">हिंदी</button>
        <button class="lang-btn" onclick="switchLang('te',this)">తెలుగు</button>
        <button class="lang-btn" onclick="switchLang('kn',this)">ಕನ್ನಡ</button>
      </div>
    </div>
  </nav>
  <div class="cat-tabs" id="catTabsExams" style="margin-top:16px;"></div>
  <div class="section" id="examGridExams"></div>
</div>

<!-- ========== SCREEN: MOCK TEST ========== -->
<div class="screen" id="screen-test">
  <div class="test-header">
    <div>
      <div class="test-title" id="testTitle">Mock Test</div>
      <div style="font-size:13px;opacity:0.8;" id="testSubtitle"></div>
    </div>
    <div class="test-meta">
      <div>Q <span id="currentQNum">1</span>/<span id="totalQNum">30</span></div>
      <div class="timer" id="testTimer">60:00</div>
      <button class="btn btn-danger btn-sm" onclick="endTest()">Submit</button>
    </div>
  </div>
  <div style="padding:16px 20px;max-width:900px;margin:0 auto;">
    <div style="background:white;border-radius:14px;padding:16px;margin-bottom:16px;box-shadow:var(--shadow);">
      <div style="font-size:13px;color:var(--text-light);margin-bottom:8px;">Progress</div>
      <div class="progress-bar-wrap" style="background:#eee;">
        <div class="progress-bar-fill" id="progressFill" style="width:0%"></div>
      </div>
    </div>
    <div class="palette-wrap">
      <div class="palette-title">Question Palette</div>
      <div class="palette-grid" id="paletteGrid"></div>
      <div style="display:flex;gap:12px;margin-top:12px;font-size:12px;flex-wrap:wrap;">
        <span><span style="display:inline-block;width:14px;height:14px;background:#e8f5e9;border-radius:3px;vertical-align:middle;"></span> Answered</span>
        <span><span style="display:inline-block;width:14px;height:14px;background:#f5f5f5;border:1px solid #ddd;border-radius:3px;vertical-align:middle;"></span> Not Answered</span>
        <span><span style="display:inline-block;width:14px;height:14px;background:#ff9800;border-radius:3px;vertical-align:middle;"></span> Marked for Review</span>
      </div>
    </div>
  </div>
  <div class="question-area">
    <div class="question-num" id="qNum">Question 1 of 30</div>
    <div class="question-text" id="questionText">Loading question...</div>
    <div class="options-list" id="optionsList"></div>
    <div class="explanation" id="explanation"></div>
    <div class="test-nav">
      <div style="display:flex;gap:10px;">
        <button class="btn btn-outline" style="border-color:var(--border);color:var(--text-mid);" onclick="prevQuestion()">← Prev</button>
        <button class="btn" style="background:#ff9800;color:white;" onclick="markForReview()">🔖 Mark</button>
      </div>
      <div style="display:flex;gap:10px;">
        <button class="btn btn-navy" onclick="nextQuestion()">Next →</button>
      </div>
    </div>
  </div>
</div>

<!-- ========== SCREEN: RESULT ========== -->
<div class="screen" id="screen-result">
  <nav class="navbar">
    <div class="navbar-brand" style="gap:10px;">
      <button class="hamburger" onclick="goHome()">←</button>
      <span style="font-family:'Baloo 2',cursive;font-weight:700;color:white;font-size:18px;">Test Result</span>
    </div>
  </nav>
  <div class="result-card" id="resultCard">
    <div class="result-score" id="resultScore">0%</div>
    <div class="result-label" id="resultLabel">Your Score</div>
    <div class="result-stats">
      <div class="result-stat"><div class="result-stat-num text-green" id="resCorrect">0</div><div class="result-stat-label">Correct</div></div>
      <div class="result-stat"><div class="result-stat-num text-saffron" id="resWrong">0</div><div class="result-stat-label">Wrong</div></div>
      <div class="result-stat"><div class="result-stat-num" id="resSkipped">0</div><div class="result-stat-label">Skipped</div></div>
    </div>
    <div style="background:var(--surface2);border-radius:12px;padding:16px;margin-bottom:20px;font-size:14px;text-align:left;">
      <div style="font-weight:700;margin-bottom:8px;">📊 Score Breakdown</div>
      <div id="scoreBreakdown"></div>
    </div>
    <div style="display:flex;gap:10px;justify-content:center;flex-wrap:wrap;">
      <button class="btn btn-navy" onclick="retakeTest()">Retake Test</button>
      <button class="btn btn-saffron" onclick="reviewAnswers()">Review Answers</button>
      <button class="btn btn-outline" style="border-color:var(--border);color:var(--text-mid);" onclick="goHome()">Home</button>
    </div>
  </div>
</div>

<!-- ========== SCREEN: PAYMENT ========== -->
<div class="screen" id="screen-payment">
  <nav class="navbar">
    <div class="navbar-brand" style="gap:10px;">
      <button class="hamburger" onclick="goHome()">←</button>
      <span style="font-family:'Baloo 2',cursive;font-weight:700;color:white;font-size:18px;">Unlock Premium</span>
    </div>
  </nav>
  <div style="padding:20px;max-width:560px;margin:0 auto;">
    <div class="payment-card">
      <div class="price-tag">
        <div class="price-old">₹9,999 / Lifetime</div>
        <div class="price-new">₹2,000</div>
        <div class="price-note">🎉 One-time payment · Lifetime access · All exams unlocked</div>
      </div>
      <ul class="features-list">
        <li>3000+ Questions for Every Exam</li>
        <li>Previous Year Papers (10+ years)</li>
        <li>Expected & Most Important Questions</li>
        <li>200+ Exam Categories</li>
        <li>English + Hindi + Regional Languages</li>
        <li>Full-Length Mock Tests with Timer</li>
        <li>Detailed Solutions & Explanations</li>
        <li>All India Rank & Performance Analytics</li>
        <li>Lifetime Updates — Never Pay Again</li>
      </ul>
      <div class="divider"></div>
      <div style="font-weight:700;margin-bottom:16px;font-size:15px;">Pay via UPI / QR Code</div>
      <div style="text-align:center;background:var(--surface2);border-radius:14px;padding:20px;margin-bottom:16px;">
        <div style="font-size:13px;color:var(--text-light);margin-bottom:8px;">Scan QR Code or pay to UPI ID</div>
        <div style="background:white;border-radius:10px;padding:12px;display:inline-block;margin-bottom:10px;">
          <!-- QR Code placeholder SVG -->
          <svg width="140" height="140" viewBox="0 0 140 140" style="display:block;">
            <rect width="140" height="140" fill="white"/>
            <!-- QR Border -->
            <rect x="10" y="10" width="40" height="40" fill="none" stroke="#000" stroke-width="5"/>
            <rect x="20" y="20" width="20" height="20" fill="#000"/>
            <rect x="90" y="10" width="40" height="40" fill="none" stroke="#000" stroke-width="5"/>
            <rect x="100" y="20" width="20" height="20" fill="#000"/>
            <rect x="10" y="90" width="40" height="40" fill="none" stroke="#000" stroke-width="5"/>
            <rect x="20" y="100" width="20" height="20" fill="#000"/>
            <!-- QR Data dots -->
            <rect x="60" y="10" width="20" height="10" fill="#000"/>
            <rect x="60" y="30" width="10" height="10" fill="#000"/>
            <rect x="10" y="60" width="20" height="10" fill="#000"/>
            <rect x="40" y="55" width="10" height="10" fill="#000"/>
            <rect x="55" y="55" width="30" height="10" fill="#000"/>
            <rect x="95" y="55" width="35" height="10" fill="#000"/>
            <rect x="55" y="70" width="15" height="10" fill="#000"/>
            <rect x="80" y="70" width="10" height="10" fill="#000"/>
            <rect x="100" y="70" width="30" height="10" fill="#000"/>
            <rect x="55" y="85" width="25" height="10" fill="#000"/>
            <rect x="90" y="85" width="40" height="10" fill="#000"/>
            <rect x="55" y="100" width="10" height="30" fill="#000"/>
            <rect x="75" y="100" width="20" height="10" fill="#000"/>
            <rect x="105" y="100" width="10" height="10" fill="#000"/>
            <rect x="75" y="120" width="55" height="10" fill="#000"/>
          </svg>
        </div>
        <div style="font-weight:700;font-size:16px;color:var(--navy);letter-spacing:1px;">bonagirispinoj-1@oksbi</div>
        <div style="font-size:12px;color:var(--text-light);margin-top:4px;">Pay exactly ₹2,000</div>
      </div>
      <div class="info-box">📸 After payment, take a screenshot of your payment confirmation and upload it below. Admin will verify and activate your account within 30 minutes.</div>
      <div class="form-group">
        <label class="form-label">Upload Payment Screenshot *</label>
        <div class="upload-zone" onclick="document.getElementById('paymentProof').click()" id="uploadZone">
          <div class="upload-zone-icon">📷</div>
          <div class="upload-zone-text">Tap to Upload Payment Screenshot</div>
          <div class="upload-zone-sub">JPG, PNG, or PDF • Max 5MB</div>
        </div>
        <input type="file" id="paymentProof" accept="image/*,application/pdf" style="display:none;" onchange="handlePaymentUpload(event)">
        <div class="uploaded-preview" id="uploadedPreview"></div>
      </div>
      <div class="form-group">
        <label class="form-label">Your Registered Email *</label>
        <input type="email" class="form-control" id="payerEmail" placeholder="your@email.com">
      </div>
      <div class="form-group">
        <label class="form-label">Your Name *</label>
        <input type="text" class="form-control" id="payerName" placeholder="Full name as in account">
      </div>
      <div class="form-group">
        <label class="form-label">UTR / Transaction ID (Optional but helps faster approval)</label>
        <input type="text" class="form-control" id="payerUTR" placeholder="e.g. 123456789012">
      </div>
      <button class="btn btn-saffron btn-full btn-lg" onclick="submitPayment()" id="paySubmitBtn">Submit Payment for Verification</button>
    </div>
  </div>
</div>

<!-- ========== SCREEN: PROFILE ========== -->
<div class="screen" id="screen-profile">
  <nav class="navbar">
    <div class="navbar-brand" style="gap:10px;">
      <button class="hamburger" onclick="goHome()">←</button>
      <span style="font-family:'Baloo 2',cursive;font-weight:700;color:white;font-size:18px;">My Profile</span>
    </div>
    <div class="navbar-actions">
      <button class="btn btn-outline btn-sm" onclick="logout()">Logout</button>
    </div>
  </nav>
  <div style="padding:20px;max-width:560px;margin:0 auto;">
    <div style="background:white;border-radius:20px;padding:28px;box-shadow:var(--shadow);margin-bottom:20px;">
      <div class="profile-pic-wrap">
        <div class="profile-pic" id="profileInitial">U</div>
        <div style="margin-top:12px;font-family:'Baloo 2',cursive;font-weight:700;font-size:22px;" id="profileName">User</div>
        <div style="font-size:14px;color:var(--text-light);" id="profileEmail"></div>
        <div id="profileBadge" style="margin-top:10px;"></div>
      </div>
      <div class="divider"></div>
      <div id="profileStats" style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:16px;text-align:center;">
        <div><div style="font-family:'Baloo 2',cursive;font-size:24px;font-weight:700;" id="statTestsTaken">0</div><div style="font-size:12px;color:var(--text-light);">Tests Taken</div></div>
        <div><div style="font-family:'Baloo 2',cursive;font-size:24px;font-weight:700;color:var(--green);" id="statAvgScore">0%</div><div style="font-size:12px;color:var(--text-light);">Avg Score</div></div>
        <div><div style="font-family:'Baloo 2',cursive;font-size:24px;font-weight:700;color:var(--saffron);" id="statStreak">0</div><div style="font-size:12px;color:var(--text-light);">Day Streak</div></div>
      </div>
    </div>
    <div style="background:white;border-radius:20px;padding:24px;box-shadow:var(--shadow);">
      <div style="font-weight:700;font-size:16px;margin-bottom:16px;">Recent Test History</div>
      <div id="testHistory"><div style="color:var(--text-light);font-size:14px;">No tests taken yet.</div></div>
    </div>
  </div>
</div>

<!-- ========== SCREEN: LOGIN ========== -->
<div class="screen" id="screen-login">
  <nav class="navbar">
    <div class="navbar-brand" style="gap:10px;">
      <button class="hamburger" onclick="goHome()">←</button>
      <span style="font-family:'Baloo 2',cursive;font-weight:700;color:white;font-size:18px;">Login</span>
    </div>
  </nav>
  <div style="padding:30px 20px;max-width:440px;margin:0 auto;">
    <div style="background:white;border-radius:20px;padding:28px;box-shadow:var(--shadow);">
      <div style="text-align:center;margin-bottom:24px;">
        <div style="font-family:'Baloo 2',cursive;font-weight:800;font-size:26px;color:var(--navy);">Welcome Back!</div>
        <div style="color:var(--text-light);font-size:14px;margin-top:4px;">Login to continue your practice</div>
      </div>
      <div class="form-group">
        <label class="form-label">Email Address</label>
        <input type="email" class="form-control" id="loginEmail" placeholder="your@email.com">
      </div>
      <div class="form-group">
        <label class="form-label">Password</label>
        <input type="password" class="form-control" id="loginPassword" placeholder="Your password">
      </div>
      <button class="btn btn-navy btn-full btn-lg" onclick="loginUser()" style="margin-bottom:14px;">Login →</button>
      <button class="btn btn-outline btn-full" style="border-color:var(--border);color:var(--text-mid);margin-bottom:14px;" onclick="loginGoogle()">🌐 Continue with Google</button>
      <div class="text-center" style="font-size:14px;color:var(--text-light);">Don't have an account? <span style="color:var(--saffron);font-weight:600;cursor:pointer;" onclick="showScreen('screen-register')">Register Free</span></div>
      <div class="text-center" style="margin-top:8px;font-size:14px;"><span style="color:var(--navy);cursor:pointer;" onclick="showAdminLogin()">Admin Login</span></div>
    </div>
  </div>
</div>

<!-- ========== SCREEN: REGISTER ========== -->
<div class="screen" id="screen-register">
  <nav class="navbar">
    <div class="navbar-brand" style="gap:10px;">
      <button class="hamburger" onclick="goHome()">←</button>
      <span style="font-family:'Baloo 2',cursive;font-weight:700;color:white;font-size:18px;">Create Free Account</span>
    </div>
  </nav>
  <div style="padding:24px 20px;max-width:480px;margin:0 auto;">
    <div style="background:white;border-radius:20px;padding:28px;box-shadow:var(--shadow);">
      <div style="text-align:center;margin-bottom:24px;">
        <div style="font-family:'Baloo 2',cursive;font-weight:800;font-size:24px;color:var(--navy);">Join ExamMaster India</div>
        <div style="color:var(--text-light);font-size:13px;">Free for life · No credit card required</div>
      </div>
      <div class="form-group">
        <label class="form-label">Full Name *</label>
        <input type="text" class="form-control" id="regName" placeholder="Your full name">
      </div>
      <div class="form-group">
        <label class="form-label">Email Address *</label>
        <input type="email" class="form-control" id="regEmail" placeholder="your@email.com">
      </div>
      <div class="form-group">
        <label class="form-label">Mobile Number *</label>
        <input type="tel" class="form-control" id="regMobile" placeholder="10-digit mobile number">
      </div>
      <div class="form-group">
        <label class="form-label">State *</label>
        <select class="form-control" id="regState">
          <option value="">Select your state</option>
          <option>Andhra Pradesh</option><option>Telangana</option><option>Tamil Nadu</option>
          <option>Karnataka</option><option>Kerala</option><option>Maharashtra</option>
          <option>Uttar Pradesh</option><option>Bihar</option><option>West Bengal</option>
          <option>Rajasthan</option><option>Gujarat</option><option>Madhya Pradesh</option>
          <option>Delhi</option><option>Punjab</option><option>Haryana</option>
          <option>Assam</option><option>Odisha</option><option>Jharkhand</option>
          <option>Chhattisgarh</option><option>Other</option>
        </select>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label class="form-label">Password *</label>
          <input type="password" class="form-control" id="regPassword" placeholder="Min 6 chars">
        </div>
        <div class="form-group">
          <label class="form-label">Confirm Password *</label>
          <input type="password" class="form-control" id="regPassword2" placeholder="Re-enter">
        </div>
      </div>
      <button class="btn btn-saffron btn-full btn-lg" onclick="registerUser()" style="margin-bottom:14px;">Create Free Account →</button>
      <div class="text-center" style="font-size:14px;color:var(--text-light);">Already have an account? <span style="color:var(--navy);font-weight:600;cursor:pointer;" onclick="showScreen('screen-login')">Login</span></div>
    </div>
  </div>
</div>

<!-- ========== SCREEN: ADMIN ========== -->
<div class="screen" id="screen-admin">
  <div class="admin-sidebar" id="adminSidebar">
    <div class="admin-sidebar-title">⚙️ Admin Panel</div>
    <div class="admin-nav-item active" onclick="adminTab('dashboard',this)">📊 Dashboard</div>
    <div class="admin-nav-item" onclick="adminTab('payments',this)">💳 Payment Approvals</div>
    <div class="admin-nav-item" onclick="adminTab('users',this)">👥 Users</div>
    <div class="admin-nav-item" onclick="adminTab('questions',this)">❓ Questions</div>
    <div class="admin-nav-item" onclick="adminTab('settings',this)">⚙️ Settings</div>
    <div class="admin-nav-item" style="margin-top:auto;border-top:1px solid rgba(255,255,255,0.15);margin-top:40px;" onclick="logout()">🚪 Logout</div>
  </div>
  <div class="admin-main" id="adminMain">
    <div class="admin-topbar">
      <button onclick="toggleAdminSidebar()" style="background:none;border:none;font-size:22px;cursor:pointer;">☰</button>
      <div class="admin-topbar-title">ExamMaster Admin</div>
      <div style="margin-left:auto;font-size:13px;color:var(--text-light);" id="adminWelcome"></div>
    </div>
    <div id="adminContent"></div>
  </div>
</div>

<!-- ========== MODAL: EXAM DETAIL ========== -->
<div class="modal-bg" id="examModal">
  <div class="modal">
    <div class="modal-header">
      <div>
        <div class="modal-title" id="examModalTitle">Exam</div>
        <div style="font-size:13px;color:var(--text-light);margin-top:4px;" id="examModalMeta"></div>
      </div>
      <button class="modal-close" onclick="closeModal('examModal')">✕</button>
    </div>
    <div class="modal-body">
      <div class="tab-bar">
        <button class="tab-btn active" onclick="examModalTab('free',this)">🆓 Free Questions</button>
        <button class="tab-btn" onclick="examModalTab('pyq',this)">📅 Prev Year Papers</button>
        <button class="tab-btn" onclick="examModalTab('important',this)">⭐ Important</button>
        <button class="tab-btn" onclick="examModalTab('fulltest',this)">📝 Full Test</button>
      </div>
      <div id="examModalBody">
        <!-- filled dynamically -->
      </div>
    </div>
  </div>
</div>

<!-- ========== MODAL: ADMIN LOGIN ========== -->
<div class="modal-bg" id="adminLoginModal">
  <div class="modal" style="max-width:380px;">
    <div class="modal-header">
      <div class="modal-title">Admin Login</div>
      <button class="modal-close" onclick="closeModal('adminLoginModal')">✕</button>
    </div>
    <div class="modal-body">
      <div class="form-group">
        <label class="form-label">Admin Email</label>
        <input type="email" class="form-control" id="adminEmail" placeholder="admin@exammaster.in">
      </div>
      <div class="form-group">
        <label class="form-label">Password</label>
        <input type="password" class="form-control" id="adminPass" placeholder="Admin password">
      </div>
      <button class="btn btn-navy btn-full" onclick="adminLogin()">Login as Admin</button>
    </div>
  </div>
</div>

<!-- Firebase -->
<script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-firestore-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-storage-compat.js"></script>

<script>
// ============================================================
// FIREBASE CONFIG — Replace with your neurocoin-ntc config
// ============================================================
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "neurocoin-ntc.firebaseapp.com",
  projectId: "neurocoin-ntc",
  storageBucket: "neurocoin-ntc.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
firebase.initializeApp(firebaseConfig);
const auth = firebase.auth();
const db = firebase.firestore();
const storage = firebase.storage();

// ============================================================
// CONSTANTS
// ============================================================
const ADMIN_EMAIL = "bonagirispinoj@gmail.com";
const UPI_ID = "bonagirispinoj-1@oksbi";
const PREMIUM_PRICE = 2000;
const WHATSAPP_NUMBER = "919110563921";
const FREE_QUESTIONS_PER_EXAM = 30;
const TOTAL_QUESTIONS_PER_EXAM = 3000;

// ============================================================
// EXAM CATEGORIES & DATA
// ============================================================
const EXAM_CATEGORIES = [
  { id: "all", label: "All Exams", icon: "📚" },
  { id: "upsc", label: "UPSC", icon: "🏛️" },
  { id: "ssc", label: "SSC", icon: "📋" },
  { id: "bank", label: "Banking", icon: "🏦" },
  { id: "railway", label: "Railways", icon: "🚂" },
  { id: "defence", label: "Defence", icon: "🎖️" },
  { id: "police", label: "Police", icon: "👮" },
  { id: "engineering", label: "Engineering", icon: "⚙️" },
  { id: "medical", label: "Medical", icon: "🏥" },
  { id: "law", label: "Law", icon: "⚖️" },
  { id: "mba", label: "MBA", icon: "💼" },
  { id: "teaching", label: "Teaching", icon: "📖" },
  { id: "state", label: "State PSC", icon: "🗺️" },
];

const ALL_EXAMS = [
  // UPSC
  {id:"ias",cat:"upsc",title:"UPSC IAS / Civil Services",icon:"🏛️",langs:["en","hi"],desc:"IAS, IPS, IFS – India's premier civil service exam",pyear:true,q:3000},
  {id:"upsc_ifs",cat:"upsc",title:"UPSC Forest Service",icon:"🌳",langs:["en","hi"],desc:"Indian Forest Service Examination",pyear:true,q:3000},
  {id:"upsc_ese",cat:"upsc",title:"UPSC Engineering Services",icon:"🔧",langs:["en","hi"],desc:"Engineering Services Exam (ESE/IES)",pyear:true,q:3000},
  {id:"upsc_cms",cat:"upsc",title:"Combined Medical Services",icon:"🩺",langs:["en","hi"],desc:"UPSC CMS for medical graduates",pyear:true,q:3000},
  {id:"upsc_capf",cat:"upsc",title:"UPSC CAPF",icon:"🛡️",langs:["en","hi"],desc:"Central Armed Police Forces",pyear:true,q:3000},
  {id:"upsc_cds",cat:"upsc",title:"CDS Examination",icon:"⚔️",langs:["en","hi"],desc:"Combined Defence Services",pyear:true,q:3000},
  {id:"upsc_nda",cat:"upsc",title:"NDA Examination",icon:"✈️",langs:["en","hi"],desc:"National Defence Academy",pyear:true,q:3000},
  {id:"upsc_epfo",cat:"upsc",title:"UPSC EPFO",icon:"💰",langs:["en","hi"],desc:"Employees' Provident Fund Organisation",pyear:true,q:3000},
  // SSC
  {id:"ssc_cgl",cat:"ssc",title:"SSC CGL",icon:"📊",langs:["en","hi"],desc:"Combined Graduate Level – Most popular SSC exam",pyear:true,q:3000},
  {id:"ssc_chsl",cat:"ssc",title:"SSC CHSL",icon:"📝",langs:["en","hi"],desc:"Combined Higher Secondary Level",pyear:true,q:3000},
  {id:"ssc_mts",cat:"ssc",title:"SSC MTS",icon:"🗂️",langs:["en","hi"],desc:"Multi Tasking Staff Examination",pyear:true,q:3000},
  {id:"ssc_cpo",cat:"ssc",title:"SSC CPO",icon:"🚨",langs:["en","hi"],desc:"SSC Central Police Organisations",pyear:true,q:3000},
  {id:"ssc_je",cat:"ssc",title:"SSC JE",icon:"🔩",langs:["en","hi"],desc:"Junior Engineer Examination",pyear:true,q:3000},
  {id:"ssc_gd",cat:"ssc",title:"SSC GD Constable",icon:"💂",langs:["en","hi"],desc:"SSC GD Constable Recruitment",pyear:true,q:3000},
  {id:"ssc_steno",cat:"ssc",title:"SSC Stenographer",icon:"⌨️",langs:["en","hi"],desc:"Stenographer Grade C & D",pyear:true,q:3000},
  // Banking
  {id:"ibps_po",cat:"bank",title:"IBPS PO",icon:"🏦",langs:["en","hi"],desc:"Probationary Officer – All public sector banks",pyear:true,q:3000},
  {id:"ibps_clerk",cat:"bank",title:"IBPS Clerk",icon:"📑",langs:["en","hi"],desc:"Clerical Cadre – All public sector banks",pyear:true,q:3000},
  {id:"ibps_so",cat:"bank",title:"IBPS SO",icon:"👔",langs:["en","hi"],desc:"Specialist Officer Recruitment",pyear:true,q:3000},
  {id:"ibps_rrb_po",cat:"bank",title:"IBPS RRB PO",icon:"🏢",langs:["en","hi"],desc:"Regional Rural Banks Officer",pyear:true,q:3000},
  {id:"sbi_po",cat:"bank",title:"SBI PO",icon:"🏛️",langs:["en","hi"],desc:"State Bank of India Probationary Officer",pyear:true,q:3000},
  {id:"sbi_clerk",cat:"bank",title:"SBI Clerk",icon:"📋",langs:["en","hi"],desc:"SBI Junior Associates",pyear:true,q:3000},
  {id:"rbi_b",cat:"bank",title:"RBI Grade B",icon:"💹",langs:["en","hi"],desc:"Reserve Bank of India Grade B Officers",pyear:true,q:3000},
  {id:"rbi_asst",cat:"bank",title:"RBI Assistant",icon:"📌",langs:["en","hi"],desc:"RBI Assistant Recruitment",pyear:true,q:3000},
  {id:"nabard",cat:"bank",title:"NABARD Grade A/B",icon:"🌾",langs:["en","hi"],desc:"Agriculture Development Bank",pyear:true,q:3000},
  {id:"lic_aao",cat:"bank",title:"LIC AAO",icon:"📊",langs:["en","hi"],desc:"Life Insurance Corporation AAO",pyear:true,q:3000},
  // Railways
  {id:"rrb_ntpc",cat:"railway",title:"RRB NTPC",icon:"🚂",langs:["en","hi"],desc:"Non-Technical Popular Categories",pyear:true,q:3000},
  {id:"rrb_groupd",cat:"railway",title:"RRB Group D",icon:"🛤️",langs:["en","hi"],desc:"Level 1 Posts – Track Maintainer, etc.",pyear:true,q:3000},
  {id:"rrb_je",cat:"railway",title:"RRB JE",icon:"⚙️",langs:["en","hi"],desc:"Junior Engineer Recruitment",pyear:true,q:3000},
  {id:"rrb_alp",cat:"railway",title:"RRB ALP",icon:"🚃",langs:["en","hi"],desc:"Assistant Loco Pilot",pyear:true,q:3000},
  {id:"rpf_const",cat:"railway",title:"RPF Constable",icon:"🚇",langs:["en","hi"],desc:"Railway Protection Force Constable",pyear:true,q:3000},
  {id:"rpf_si",cat:"railway",title:"RPF SI",icon:"🚆",langs:["en","hi"],desc:"Railway Protection Force Sub Inspector",pyear:true,q:3000},
  // Defence
  {id:"afcat",cat:"defence",title:"AFCAT",icon:"✈️",langs:["en","hi"],desc:"Air Force Common Admission Test",pyear:true,q:3000},
  {id:"agniveer_army",cat:"defence",title:"Agniveer Army",icon:"🎖️",langs:["en","hi"],desc:"Indian Army Agniveer Recruitment",pyear:true,q:3000},
  {id:"agniveer_navy",cat:"defence",title:"Agniveer Navy",icon:"⚓",langs:["en","hi"],desc:"Indian Navy Agniveer Recruitment",pyear:true,q:3000},
  {id:"agniveer_af",cat:"defence",title:"Agniveer Air Force",icon:"🛩️",langs:["en","hi"],desc:"Indian Air Force Agniveer",pyear:true,q:3000},
  {id:"navy_ssr",cat:"defence",title:"Navy SSR",icon:"🚢",langs:["en","hi"],desc:"Senior Secondary Recruits",pyear:true,q:3000},
  {id:"coast_guard",cat:"defence",title:"Coast Guard Navik",icon:"⛵",langs:["en","hi"],desc:"Indian Coast Guard Navik GD/DB",pyear:true,q:3000},
  // Police
  {id:"ts_police_si",cat:"police",title:"TS Police SI",icon:"👮",langs:["en","hi","te"],desc:"Telangana State Police Sub Inspector",pyear:true,q:3000},
  {id:"ts_constable",cat:"police",title:"TS Police Constable",icon:"💂",langs:["en","hi","te"],desc:"Telangana Police Constable",pyear:true,q:3000},
  {id:"ap_police_si",cat:"police",title:"AP Police SI",icon:"👮",langs:["en","hi","te"],desc:"Andhra Pradesh Police Sub Inspector",pyear:true,q:3000},
  {id:"ap_constable",cat:"police",title:"AP Police Constable",icon:"💂",langs:["en","hi","te"],desc:"Andhra Pradesh Police Constable",pyear:true,q:3000},
  {id:"crpf",cat:"police",title:"CRPF",icon:"🛡️",langs:["en","hi"],desc:"Central Reserve Police Force",pyear:true,q:3000},
  {id:"bsf",cat:"police",title:"BSF",icon:"🏔️",langs:["en","hi"],desc:"Border Security Force",pyear:true,q:3000},
  {id:"cisf",cat:"police",title:"CISF",icon:"🏭",langs:["en","hi"],desc:"Central Industrial Security Force",pyear:true,q:3000},
  {id:"state_si",cat:"police",title:"State SI (General)",icon:"🚓",langs:["en","hi"],desc:"State Police Sub Inspector",pyear:true,q:3000},
  // Engineering
  {id:"jee_main",cat:"engineering",title:"JEE Main",icon:"🔬",langs:["en","hi"],desc:"Joint Entrance Exam – B.Tech admissions",pyear:true,q:3000},
  {id:"jee_adv",cat:"engineering",title:"JEE Advanced",icon:"🧪",langs:["en","hi"],desc:"IIT Admission – JEE Advanced",pyear:true,q:3000},
  {id:"bitsat",cat:"engineering",title:"BITSAT",icon:"🔭",langs:["en"],desc:"BITS Pilani Admission Test",pyear:true,q:3000},
  {id:"gate",cat:"engineering",title:"GATE",icon:"🎓",langs:["en"],desc:"Graduate Aptitude Test in Engineering",pyear:true,q:3000},
  {id:"eamcet",cat:"engineering",title:"TS EAPCET (EAMCET)",icon:"📐",langs:["en","hi","te"],desc:"Engineering & Medical Entrance – Telangana",pyear:true,q:3000},
  {id:"ap_eamcet",cat:"engineering",title:"AP EAPCET (EAMCET)",icon:"📏",langs:["en","hi","te"],desc:"Engineering & Medical – Andhra Pradesh",pyear:true,q:3000},
  {id:"kcet",cat:"engineering",title:"KCET Karnataka",icon:"🔧",langs:["en","kn"],desc:"Karnataka Common Entrance Test",pyear:true,q:3000},
  {id:"mhtcet",cat:"engineering",title:"MHT CET",icon:"⚗️",langs:["en","hi"],desc:"Maharashtra Common Entrance Test",pyear:true,q:3000},
  // Medical
  {id:"neet_ug",cat:"medical",title:"NEET UG",icon:"🏥",langs:["en","hi"],desc:"National Eligibility cum Entrance Test UG",pyear:true,q:3000},
  {id:"neet_pg",cat:"medical",title:"NEET PG",icon:"🩺",langs:["en"],desc:"Medical PG Admissions – All India",pyear:true,q:3000},
  {id:"aiims",cat:"medical",title:"AIIMS Nursing",icon:"💉",langs:["en","hi"],desc:"AIIMS Nursing Entrance",pyear:true,q:3000},
  {id:"gpat",cat:"medical",title:"GPAT",icon:"💊",langs:["en"],desc:"Graduate Pharmacy Aptitude Test",pyear:true,q:3000},
  // Law
  {id:"clat",cat:"law",title:"CLAT",icon:"⚖️",langs:["en"],desc:"Common Law Admission Test",pyear:true,q:3000},
  {id:"ailet",cat:"law",title:"AILET",icon:"📜",langs:["en"],desc:"NLU Delhi Law Entrance",pyear:true,q:3000},
  {id:"ts_lawcet",cat:"law",title:"TS LAWCET",icon:"🏛️",langs:["en","te"],desc:"Telangana Law Common Entrance Test",pyear:true,q:3000},
  {id:"ap_lawcet",cat:"law",title:"AP LAWCET",icon:"⚖️",langs:["en","te"],desc:"Andhra Pradesh Law Entrance",pyear:true,q:3000},
  // MBA
  {id:"cat",cat:"mba",title:"CAT",icon:"💼",langs:["en"],desc:"Common Admission Test – IIM entrance",pyear:true,q:3000},
  {id:"xat",cat:"mba",title:"XAT",icon:"📊",langs:["en"],desc:"Xavier Aptitude Test – XLRI",pyear:true,q:3000},
  {id:"snap",cat:"mba",title:"SNAP",icon:"📈",langs:["en"],desc:"Symbiosis National Aptitude Test",pyear:true,q:3000},
  {id:"ts_icet",cat:"mba",title:"TS ICET",icon:"🎯",langs:["en","te"],desc:"Telangana MBA/MCA Entrance",pyear:true,q:3000},
  {id:"ap_icet",cat:"mba",title:"AP ICET",icon:"📌",langs:["en","te"],desc:"Andhra Pradesh MBA/MCA Entrance",pyear:true,q:3000},
  // Teaching
  {id:"ctet",cat:"teaching",title:"CTET",icon:"📖",langs:["en","hi"],desc:"Central Teacher Eligibility Test",pyear:true,q:3000},
  {id:"ts_tet",cat:"teaching",title:"TS TET",icon:"✏️",langs:["en","hi","te"],desc:"Telangana Teacher Eligibility Test",pyear:true,q:3000},
  {id:"ap_tet",cat:"teaching",title:"AP TET",icon:"📚",langs:["en","hi","te"],desc:"Andhra Pradesh Teacher Eligibility",pyear:true,q:3000},
  {id:"ts_dsc",cat:"teaching",title:"TS DSC / TRT",icon:"🎓",langs:["en","hi","te"],desc:"Telangana Teacher Recruitment Test",pyear:true,q:3000},
  {id:"ap_dsc",cat:"teaching",title:"AP DSC",icon:"🏫",langs:["en","hi","te"],desc:"Andhra Pradesh DSC Teacher Recruitment",pyear:true,q:3000},
  {id:"ugc_net",cat:"teaching",title:"UGC NET",icon:"🔬",langs:["en","hi"],desc:"University Grants Commission NET",pyear:true,q:3000},
  {id:"csir_net",cat:"teaching",title:"CSIR NET",icon:"🧬",langs:["en"],desc:"CSIR National Eligibility Test",pyear:true,q:3000},
  // State PSC
  {id:"tspsc_g1",cat:"state",title:"TSPSC Group 1",icon:"🏛️",langs:["en","hi","te"],desc:"Telangana PSC Group 1 – Deputy Collector",pyear:true,q:3000},
  {id:"tspsc_g2",cat:"state",title:"TSPSC Group 2",icon:"📋",langs:["en","hi","te"],desc:"Telangana PSC Group 2",pyear:true,q:3000},
  {id:"tspsc_g3",cat:"state",title:"TSPSC Group 3",icon:"📝",langs:["en","hi","te"],desc:"Telangana PSC Group 3",pyear:true,q:3000},
  {id:"tspsc_g4",cat:"state",title:"TSPSC Group 4",icon:"📄",langs:["en","hi","te"],desc:"Telangana PSC Group 4",pyear:true,q:3000},
  {id:"appsc_g1",cat:"state",title:"APPSC Group 1",icon:"🏛️",langs:["en","hi","te"],desc:"Andhra PSC Group 1 – Deputy Collector",pyear:true,q:3000},
  {id:"appsc_g2",cat:"state",title:"APPSC Group 2",icon:"📋",langs:["en","hi","te"],desc:"Andhra PSC Group 2",pyear:true,q:3000},
  {id:"appsc_g3",cat:"state",title:"APPSC Group 3",icon:"📝",langs:["en","hi","te"],desc:"Andhra PSC Group 3",pyear:true,q:3000},
  {id:"tnpsc",cat:"state",title:"TNPSC Group 1-4",icon:"🌴",langs:["en","ta"],desc:"Tamil Nadu PSC",pyear:true,q:3000},
  {id:"kpsc",cat:"state",title:"KPSC",icon:"🏔️",langs:["en","kn"],desc:"Karnataka Public Service Commission",pyear:true,q:3000},
  {id:"mpsc",cat:"state",title:"MPSC Maharashtra",icon:"🏙️",langs:["en","hi"],desc:"Maharashtra PSC",pyear:true,q:3000},
  {id:"uppsc",cat:"state",title:"UPPSC",icon:"🌾",langs:["en","hi"],desc:"Uttar Pradesh PSC",pyear:true,q:3000},
  {id:"bpsc",cat:"state",title:"BPSC Bihar",icon:"🌻",langs:["en","hi"],desc:"Bihar Public Service Commission",pyear:true,q:3000},
  {id:"wbpsc",cat:"state",title:"WBPSC",icon:"🐯",langs:["en","hi"],desc:"West Bengal PSC",pyear:true,q:3000},
  {id:"ts_polycet",cat:"state",title:"TS POLYCET",icon:"🔬",langs:["en","te"],desc:"Telangana Polytechnic Entrance",pyear:true,q:3000},
  {id:"ts_ecet",cat:"state",title:"TS ECET",icon:"⚙️",langs:["en","te"],desc:"Telangana Engineering Common Entrance",pyear:true,q:3000},
  {id:"ts_pgecet",cat:"state",title:"TS PGECET",icon:"🎓",langs:["en","te"],desc:"Telangana PG Engineering Entrance",pyear:true,q:3000},
  {id:"ts_edcet",cat:"state",title:"TS EdCET",icon:"📖",langs:["en","te"],desc:"Telangana Education Common Entrance",pyear:true,q:3000},
];

// ============================================================
// SAMPLE QUESTIONS (Template — 10 per exam; in production these
// are loaded from Firestore. Admin adds questions via panel.)
// ============================================================
function getSampleQuestions(examId, type = "free") {
  // Generate templated questions based on exam type
  const templates = {
    upsc: [
      { q: "Which Article of the Indian Constitution deals with the Right to Equality?", opts: ["Article 12","Article 14","Article 16","Article 19"], ans: 1, exp: "Article 14 guarantees Right to Equality before law and equal protection of laws.", year: "2023" },
      { q: "The concept of 'Basic Structure' of the Constitution was established in which case?", opts: ["Golaknath Case","Kesavananda Bharati Case","Minerva Mills Case","Maneka Gandhi Case"], ans: 1, exp: "Kesavananda Bharati v. State of Kerala (1973) established the Basic Structure doctrine.", year: "2022" },
      { q: "Who was the Constitutional Advisor to the Constituent Assembly?", opts: ["Dr. B.R. Ambedkar","Sir B.N. Rau","Jawaharlal Nehru","Sardar Patel"], ans: 1, exp: "Sir Benegal Narsing Rau was the Constitutional Adviser to the Constituent Assembly.", year: "2023" },
      { q: "Which of the following is a feature of Indian federalism?", opts: ["Equal representation of states in Parliament","Dual citizenship","Single citizenship","Independent state constitutions"], ans: 2, exp: "India has a single citizenship system, unlike the USA where dual citizenship exists.", year: "2021" },
      { q: "The Preamble of India describes India as:", opts: ["Federal Republic","Sovereign Democratic Republic","Sovereign Socialist Secular Democratic Republic","None of these"], ans: 2, exp: "India is a Sovereign, Socialist, Secular, Democratic Republic as per the Preamble (42nd Amendment added Socialist and Secular).", year: "2022" },
      { q: "Which Schedule of the Constitution contains Provisions for disqualification of members of Parliament on ground of defection?", opts: ["8th Schedule","9th Schedule","10th Schedule","11th Schedule"], ans: 2, exp: "The 10th Schedule (Anti-Defection Law) was added by 52nd Constitutional Amendment, 1985.", year: "2020" },
      { q: "NITI Aayog replaced which body?", opts: ["Finance Commission","Planning Commission","National Advisory Council","Economic Advisory Council"], ans: 1, exp: "NITI Aayog (National Institution for Transforming India) replaced the Planning Commission in 2015.", year: "2019" },
      { q: "The minimum age for becoming the President of India is:", opts: ["25 years","30 years","35 years","40 years"], ans: 2, exp: "A person must be at least 35 years of age to become the President of India (Article 58).", year: "2021" },
      { q: "Which river is known as the 'Sorrow of Bihar'?", opts: ["Son","Gandak","Kosi","Bagmati"], ans: 2, exp: "The Kosi River is called the 'Sorrow of Bihar' due to its frequent and devastating floods.", year: "2022" },
      { q: "The Chairman of the Rajya Sabha is:", opts: ["Speaker elected by Rajya Sabha","Vice President of India","President of India","Prime Minister"], ans: 1, exp: "The Vice President of India is ex-officio Chairman of the Rajya Sabha (Article 89).", year: "2023" },
    ],
    ssc: [
      { q: "If 15% of x = 20% of y, then x:y = ?", opts: ["3:4","4:3","5:4","4:5"], ans: 1, exp: "15x/100 = 20y/100 → 15x = 20y → x/y = 20/15 = 4/3", year: "2023" },
      { q: "A train travels 360 km in 4 hours. Its speed in m/s is:", opts: ["25 m/s","20 m/s","30 m/s","15 m/s"], ans: 0, exp: "Speed = 360/4 = 90 km/h = 90 × (5/18) = 25 m/s", year: "2022" },
      { q: "The synonym of 'Verbose' is:", opts: ["Concise","Wordy","Silent","Brief"], ans: 1, exp: "Verbose means using more words than necessary, so Wordy is the correct synonym.", year: "2023" },
      { q: "Which gas is known as 'Laughing Gas'?", opts: ["CO2","N2O","SO2","NO2"], ans: 1, exp: "Nitrous oxide (N2O) is known as laughing gas due to its euphoric effects.", year: "2021" },
      { q: "Find the missing number: 2, 6, 12, 20, 30, ?", opts: ["40","42","44","46"], ans: 1, exp: "Pattern: n(n+1). Next = 6×7 = 42", year: "2022" },
      { q: "In a code, 'COMPUTER' is written as 'RFUVQNPC'. How is 'SCIENCE' coded?", opts: ["DPJDMFG","TDJFODF","EOFJTFOD","DPJFODM"], ans: 1, exp: "Each letter is shifted one position forward in the alphabet.", year: "2020" },
      { q: "The SI unit of electric current is:", opts: ["Volt","Ohm","Ampere","Watt"], ans: 2, exp: "Ampere (A) is the SI unit of electric current, named after André-Marie Ampère.", year: "2023" },
      { q: "Which planet is known as the Red Planet?", opts: ["Venus","Mars","Jupiter","Saturn"], ans: 1, exp: "Mars appears red due to iron oxide (rust) on its surface.", year: "2022" },
      { q: "A can do work in 12 days, B in 18 days. Together they finish in:", opts: ["7 days","7.2 days","6 days","8 days"], ans: 1, exp: "Combined rate = 1/12 + 1/18 = 5/36. Days = 36/5 = 7.2 days", year: "2021" },
      { q: "The Right to Education Act, 2009 provides free education for children aged:", opts: ["4-10 years","5-14 years","6-14 years","6-16 years"], ans: 2, exp: "RTE Act guarantees free and compulsory education for children of 6 to 14 years.", year: "2023" },
    ],
    bank: [
      { q: "NABARD stands for:", opts: ["National Bank for Agriculture and Rural Development","National Bureau of Agriculture Resources and Development","National Banking and Rural Development","None of these"], ans: 0, exp: "NABARD – National Bank for Agriculture and Rural Development, established 1982.", year: "2023" },
      { q: "What is the full form of RTGS?", opts: ["Real Time Gross Settlement","Real Trade Gross System","Rapid Transfer Gross Settlement","Real Time General Settlement"], ans: 0, exp: "RTGS = Real Time Gross Settlement, used for large-value fund transfers.", year: "2022" },
      { q: "The minimum balance in a Jan Dhan account is:", opts: ["₹500","₹1000","Zero","₹100"], ans: 2, exp: "Jan Dhan accounts have zero minimum balance requirement.", year: "2023" },
      { q: "Which committee recommended the merger of development finance institutions with commercial banks?", opts: ["Narasimham Committee","Chakravarthy Committee","Rangarajan Committee","Kelkar Committee"], ans: 0, exp: "Narasimham Committee (1991 and 1998) recommended financial sector reforms.", year: "2021" },
      { q: "CRR stands for:", opts: ["Credit Reserve Ratio","Cash Reserve Ratio","Central Reserve Rate","Current Ratio Reserve"], ans: 1, exp: "CRR – Cash Reserve Ratio – the portion of deposits banks must keep with RBI.", year: "2022" },
      { q: "Which is NOT a function of RBI?", opts: ["Banker's Bank","Issue of Currency Notes","Accepting Deposits from Public","Management of Foreign Exchange"], ans: 2, exp: "RBI does not accept deposits from the public. That is a commercial bank function.", year: "2023" },
      { q: "SLR stands for:", opts: ["Statutory Liquidity Ratio","Standard Liquidity Rate","Scheduled Liquidity Ratio","Simple Loan Rate"], ans: 0, exp: "SLR – Statutory Liquidity Ratio – mandatory liquid assets banks must maintain.", year: "2020" },
      { q: "The headquarters of World Bank is in:", opts: ["New York","Geneva","Washington D.C.","London"], ans: 2, exp: "The World Bank Group is headquartered in Washington, D.C., USA.", year: "2022" },
      { q: "The monetary policy in India is formulated by:", opts: ["Finance Ministry","Planning Commission","Reserve Bank of India","SEBI"], ans: 2, exp: "The Monetary Policy Committee (MPC) of RBI formulates India's monetary policy.", year: "2023" },
      { q: "IMPS allows fund transfer:", opts: ["Only on working days","24×7 including holidays","Only between 8am and 8pm","Only on weekdays"], ans: 1, exp: "IMPS – Immediate Payment Service – operates 24×7 including holidays.", year: "2021" },
    ],
    neet_ug: [
      { q: "The powerhouse of the cell is:", opts: ["Ribosome","Nucleus","Mitochondria","Golgi Apparatus"], ans: 2, exp: "Mitochondria produce ATP through cellular respiration, hence called powerhouse of the cell.", year: "2023" },
      { q: "Which nitrogenous base is found in RNA but not in DNA?", opts: ["Adenine","Guanine","Uracil","Cytosine"], ans: 2, exp: "RNA contains Uracil instead of Thymine (found in DNA).", year: "2022" },
      { q: "The process by which plants make food using sunlight is:", opts: ["Respiration","Photosynthesis","Transpiration","Absorption"], ans: 1, exp: "Photosynthesis converts CO₂ and water into glucose using sunlight (chlorophyll).", year: "2023" },
      { q: "Which blood group is the universal donor?", opts: ["A","B","AB","O"], ans: 3, exp: "Blood group O negative (O-) is the universal donor as it lacks A, B, and Rh antigens.", year: "2021" },
      { q: "The atomic number of Carbon is:", opts: ["6","12","8","14"], ans: 0, exp: "Carbon has atomic number 6 and mass number 12.", year: "2022" },
      { q: "Newton's second law of motion states F = ?", opts: ["mv","ma","mv²","m/a"], ans: 1, exp: "F = ma. Force equals mass multiplied by acceleration (Newton's second law).", year: "2023" },
      { q: "Which organelle is responsible for protein synthesis?", opts: ["Ribosome","Lysosome","Centrosome","Vacuole"], ans: 0, exp: "Ribosomes are the site of protein synthesis (translation of mRNA).", year: "2022" },
      { q: "The study of heredity is called:", opts: ["Ecology","Genetics","Taxonomy","Physiology"], ans: 1, exp: "Genetics is the branch of biology dealing with heredity and variation.", year: "2021" },
      { q: "Which acid is present in vinegar?", opts: ["Hydrochloric acid","Acetic acid","Citric acid","Lactic acid"], ans: 1, exp: "Vinegar contains 5-8% acetic acid (ethanoic acid, CH₃COOH).", year: "2023" },
      { q: "The SI unit of work done is:", opts: ["Newton","Pascal","Joule","Watt"], ans: 2, exp: "Joule (J) is the SI unit of work and energy. 1 J = 1 N·m.", year: "2020" },
    ],
    eamcet: [
      { q: "If f(x) = x² + 3x + 2, what is f(2)?", opts: ["8","10","12","14"], ans: 2, exp: "f(2) = 4 + 6 + 2 = 12", year: "2023" },
      { q: "The derivative of sin(x) is:", opts: ["cos(x)","-cos(x)","tan(x)","-sin(x)"], ans: 0, exp: "d/dx[sin(x)] = cos(x)", year: "2022" },
      { q: "∫x² dx = ?", opts: ["2x","x³/3 + C","x²/2 + C","3x²"], ans: 1, exp: "∫x² dx = x³/3 + C (by power rule of integration)", year: "2023" },
      { q: "Force = Mass × ?", opts: ["Velocity","Speed","Acceleration","Momentum"], ans: 2, exp: "F = ma (Newton's Second Law of Motion)", year: "2021" },
      { q: "The resistance of a conductor depends on its:", opts: ["Color","Length and Area","Weight","Temperature only"], ans: 1, exp: "R = ρL/A — resistance depends on resistivity, length and cross-sectional area.", year: "2022" },
      { q: "The chemical formula of water is:", opts: ["H₂O₂","HO","H₂O","H₃O"], ans: 2, exp: "Water is H₂O — two hydrogen atoms bonded with one oxygen atom.", year: "2023" },
      { q: "log₁₀(100) = ?", opts: ["10","2","1","100"], ans: 1, exp: "log₁₀(100) = log₁₀(10²) = 2", year: "2021" },
      { q: "Which is the most electronegative element?", opts: ["Oxygen","Chlorine","Fluorine","Nitrogen"], ans: 2, exp: "Fluorine (F) is the most electronegative element on the Pauling scale (4.0).", year: "2022" },
      { q: "The value of sin(30°) is:", opts: ["1","√3/2","1/2","0"], ans: 2, exp: "sin(30°) = 1/2. Standard trigonometric value.", year: "2023" },
      { q: "Speed of light in vacuum is approximately:", opts: ["3×10⁸ m/s","3×10⁶ m/s","3×10¹⁰ m/s","3×10⁴ m/s"], ans: 0, exp: "Speed of light c ≈ 3 × 10⁸ m/s in vacuum.", year: "2022" },
    ],
    police: [
      { q: "Article 21 of the Indian Constitution deals with:", opts: ["Right to Equality","Right to Freedom","Right to Life and Personal Liberty","Right against Exploitation"], ans: 2, exp: "Article 21 guarantees Right to Life and Personal Liberty — no person shall be deprived except by procedure established by law.", year: "2023" },
      { q: "FIR stands for:", opts: ["First Information Report","Final Investigation Report","Force Inquiry Record","Federal Intelligence Report"], ans: 0, exp: "FIR – First Information Report, filed under Section 154 of CrPC.", year: "2022" },
      { q: "IPC stands for:", opts: ["Indian Penal Code","Indian Police Code","Indian Public Code","Indian Protection Code"], ans: 0, exp: "IPC – Indian Penal Code, enacted in 1860. Defines offences and punishments.", year: "2023" },
      { q: "The maximum age for a person to join police constable in most states is:", opts: ["21","25","28","30"], ans: 2, exp: "Most states have an upper age limit of 25-28 years for Police Constable recruitment.", year: "2021" },
      { q: "A person arrested by police must be produced before a magistrate within:", opts: ["12 hours","24 hours","48 hours","72 hours"], ans: 1, exp: "Article 22 and Section 57 CrPC: Arrested person must be produced before magistrate within 24 hours.", year: "2022" },
      { q: "The Headquarters of Telangana Police is in:", opts: ["Warangal","Hyderabad","Nizamabad","Karimnagar"], ans: 1, exp: "Telangana State Police Headquarters is located in Hyderabad.", year: "2023" },
      { q: "Which section of IPC deals with Murder?", opts: ["Section 300","Section 302","Section 304","Section 307"], ans: 1, exp: "Section 302 IPC deals with punishment for Murder — death or life imprisonment.", year: "2021" },
      { q: "The National Police Academy is located at:", opts: ["Hyderabad","Mumbai","Delhi","Dehradun"], ans: 0, exp: "Sardar Vallabhbhai Patel National Police Academy (SVPNPA) is in Hyderabad.", year: "2022" },
      { q: "DNA profiling was first used in criminal investigation by:", opts: ["Alec Jeffreys","Francis Crick","James Watson","William Harvey"], ans: 0, exp: "Alec Jeffreys developed DNA fingerprinting in 1984 at Leicester University, UK.", year: "2020" },
      { q: "Which article of Indian Constitution prohibits human trafficking?", opts: ["Article 23","Article 24","Article 25","Article 21"], ans: 0, exp: "Article 23 prohibits traffic in human beings and forced labour.", year: "2023" },
    ],
    teaching: [
      { q: "Bloom's taxonomy classifies educational objectives into how many domains?", opts: ["2","3","4","5"], ans: 1, exp: "Bloom's Taxonomy has 3 domains: Cognitive, Affective, and Psychomotor.", year: "2023" },
      { q: "The Right to Education Act was enacted in the year:", opts: ["2005","2007","2009","2011"], ans: 2, exp: "The Right of Children to Free and Compulsory Education Act was enacted in 2009.", year: "2022" },
      { q: "Jean Piaget's theory of cognitive development has how many stages?", opts: ["2","3","4","5"], ans: 2, exp: "Piaget proposed 4 stages: Sensorimotor, Preoperational, Concrete Operational, Formal Operational.", year: "2023" },
      { q: "Which is NOT a principle of child development?", opts: ["Development is continuous","All children develop at same rate","Development proceeds from general to specific","Development is sequential"], ans: 1, exp: "Development varies among children — all children do NOT develop at the same rate.", year: "2021" },
      { q: "NCF stands for:", opts: ["National Curriculum Framework","National Child Foundation","National Class Format","National Content Framework"], ans: 0, exp: "NCF – National Curriculum Framework, developed by NCERT. Latest: NCF 2023.", year: "2022" },
      { q: "Formative assessment is done:", opts: ["At the end of the year","During the teaching-learning process","Before starting a course","Only by external evaluators"], ans: 1, exp: "Formative assessment is ongoing, done during instruction to monitor learning progress.", year: "2023" },
      { q: "Vygotsky's Zone of Proximal Development (ZPD) refers to:", opts: ["What a child can do alone","The gap between actual and potential development","IQ level of children","Learning speed"], ans: 1, exp: "ZPD is the distance between actual developmental level and potential development under guidance.", year: "2021" },
      { q: "DIET stands for:", opts: ["District Institute of Education and Training","Department of Indian Education and Training","Direct Institute for Elementary Teaching","None of these"], ans: 0, exp: "DIET – District Institute of Education and Training, provides pre-service and in-service teacher training.", year: "2022" },
      { q: "Inclusive education means:", opts: ["Education only for disabled","Education for all children in regular schools","Special schools for differently-abled","Home schooling"], ans: 1, exp: "Inclusive education integrates all children, including those with disabilities, in regular mainstream classrooms.", year: "2023" },
      { q: "The father of Kindergarten method of education is:", opts: ["John Dewey","Friedrich Froebel","Montessori","Rousseau"], ans: 1, exp: "Friedrich Froebel (1782-1852) established the first Kindergarten and is known as its father.", year: "2020" },
    ],
    default: [
      { q: "The Constitution of India was adopted on:", opts: ["15 August 1947","26 January 1950","26 November 1949","2 October 1948"], ans: 2, exp: "The Constitution was adopted by the Constituent Assembly on 26 November 1949 and came into force on 26 January 1950.", year: "2023" },
      { q: "India's currency is managed by:", opts: ["State Bank of India","Finance Ministry","Reserve Bank of India","SEBI"], ans: 2, exp: "The Reserve Bank of India (RBI) manages India's currency and monetary policy.", year: "2022" },
      { q: "Which is the largest continent?", opts: ["Africa","Asia","North America","Europe"], ans: 1, exp: "Asia is the largest continent, covering about 44.58 million km², and home to 60% of world's population.", year: "2021" },
      { q: "The speed of sound in air at 0°C is approximately:", opts: ["330 m/s","343 m/s","300 m/s","360 m/s"], ans: 1, exp: "Speed of sound in air at 0°C ≈ 331 m/s; at 20°C ≈ 343 m/s.", year: "2022" },
      { q: "Who is known as the 'Iron Man of India'?", opts: ["Mahatma Gandhi","Jawaharlal Nehru","Sardar Vallabhbhai Patel","Subhas Chandra Bose"], ans: 2, exp: "Sardar Vallabhbhai Patel is called the Iron Man of India for his role in unifying 562 princely states.", year: "2023" },
      { q: "What is the capital of Australia?", opts: ["Sydney","Melbourne","Canberra","Perth"], ans: 2, exp: "Canberra is the capital of Australia, chosen as a compromise between Sydney and Melbourne.", year: "2021" },
      { q: "Water boils at what temperature at standard pressure?", opts: ["90°C","95°C","100°C","105°C"], ans: 2, exp: "Water boils at 100°C (212°F) at standard atmospheric pressure (1 atm).", year: "2022" },
      { q: "The chemical symbol for Gold is:", opts: ["Go","Gd","Au","Ag"], ans: 2, exp: "Gold's chemical symbol 'Au' comes from the Latin word 'Aurum'.", year: "2023" },
      { q: "How many bones are in the adult human body?", opts: ["196","206","216","226"], ans: 1, exp: "The adult human body has 206 bones. Babies have about 270-300 bones that fuse over time.", year: "2021" },
      { q: "Which planet is closest to the Sun?", opts: ["Venus","Earth","Mars","Mercury"], ans: 3, exp: "Mercury is the closest planet to the Sun, orbiting at an average distance of about 57.9 million km.", year: "2022" },
    ],
  };

  // Map exam categories to question banks
  const catMap = {
    upsc: "upsc", ssc: "ssc", bank: "bank", railway: "ssc", defence: "default",
    police: "police", engineering: "eamcet", medical: "neet_ug", law: "default",
    mba: "bank", teaching: "teaching", state: "upsc"
  };
  
  const examData = ALL_EXAMS.find(e => e.id === examId);
  const catKey = examData ? catMap[examData.cat] || "default" : "default";
  
  // Override by specific exam id
  if (examId === "neet_ug" || examId === "neet_pg" || examId === "aiims") return templates.neet_ug;
  if (["eamcet","ap_eamcet","jee_main","jee_adv","gate","kcet","mhtcet"].includes(examId)) return templates.eamcet;
  if (["ias","upsc_ifs","upsc_ese","upsc_nda","upsc_cds","upsc_epfo","upsc_capf","upsc_cms"].includes(examId)) return templates.upsc;
  if (["ssc_cgl","ssc_chsl","ssc_mts","ssc_cpo","ssc_je","ssc_gd","ssc_steno"].includes(examId)) return templates.ssc;
  if (["ibps_po","ibps_clerk","sbi_po","sbi_clerk","rbi_b","rbi_asst","nabard","lic_aao","ibps_so","ibps_rrb_po"].includes(examId)) return templates.bank;
  if (examId.includes("police") || examId.includes("constable") || examId.includes("bsf") || examId.includes("crpf") || examId.includes("cisf")) return templates.police;
  if (examId.includes("tet") || examId.includes("dsc") || examId.includes("trt") || examId.includes("ctet") || examId.includes("ugc")) return templates.teaching;
  
  return templates[catKey] || templates.default;
}

// ============================================================
// APP STATE
// ============================================================
let appState = {
  currentUser: null,
  isPremium: false,
  currentExam: null,
  currentTest: { questions: [], answers: [], marked: [], current: 0, timer: null, timeLeft: 0 },
  currentLang: 'en',
  currentCat: 'all',
  adminLoggedIn: false,
  testType: 'free',
};

// ============================================================
// ANTI-CHEAT
// ============================================================
let cheatCount = 0;
let testActive = false;
document.addEventListener('visibilitychange', () => {
  if (!testActive) return;
  if (document.hidden) {
    cheatCount++;
    document.getElementById('cheatAlert').style.display = 'block';
    logCheatAttempt();
    if (cheatCount >= 3) {
      showToast("⚠️ Too many tab switches. Test auto-submitted.");
      setTimeout(() => endTest(), 2000);
    }
  }
});
window.addEventListener('blur', () => {
  if (!testActive) return;
  cheatCount++;
  if (cheatCount >= 3) {
    showToast("⚠️ Window focus lost too many times. Test auto-submitted.");
    setTimeout(() => endTest(), 2000);
  }
});
// Disable right-click during test
document.addEventListener('contextmenu', (e) => { if (testActive) e.preventDefault(); });
// Disable copy-paste during test
document.addEventListener('keydown', (e) => {
  if (testActive && (e.ctrlKey || e.metaKey) && ['c','v','a','x'].includes(e.key.toLowerCase())) {
    e.preventDefault();
    showToast("⚠️ Copy/paste disabled during test");
  }
});
function logCheatAttempt() {
  if (appState.currentUser) {
    db.collection("cheatLogs").add({
      userId: appState.currentUser.uid,
      examId: appState.currentExam?.id || "unknown",
      count: cheatCount, timestamp: firebase.firestore.FieldValue.serverTimestamp()
    }).catch(() => {});
  }
}
function dismissCheatAlert() {
  document.getElementById('cheatAlert').style.display = 'none';
}

// ============================================================
// SCREEN MANAGEMENT
// ============================================================
function showScreen(id) {
  document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  window.scrollTo(0, 0);
  if (id === 'screen-home' || id === 'screen-exams') renderExamGrid(id);
  if (id === 'screen-admin') renderAdminDashboard();
  if (id === 'screen-profile') renderProfile();
}
function goHome() { showScreen('screen-home'); }

// ============================================================
// LANGUAGE
// ============================================================
function switchLang(lang, btn) {
  appState.currentLang = lang;
  document.querySelectorAll('#langSwitcher .lang-btn').forEach(b => b.classList.remove('active'));
  if (btn) btn.classList.add('active');
  showToast(`Language: ${lang === 'en' ? 'English' : lang === 'hi' ? 'Hindi' : lang === 'te' ? 'Telugu' : 'Kannada'}`);
}

// ============================================================
// EXAM GRID RENDERING
// ============================================================
function renderCategoryTabs(containerId, gridId) {
  const cont = document.getElementById(containerId);
  if (!cont) return;
  cont.innerHTML = EXAM_CATEGORIES.map(c =>
    `<div class="cat-tab ${c.id === appState.currentCat ? 'active' : ''}" onclick="setCategory('${c.id}','${containerId}','${gridId}')">${c.icon} ${c.label}</div>`
  ).join('');
}
function setCategory(catId, tabsId, gridId) {
  appState.currentCat = catId;
  renderCategoryTabs(tabsId, gridId);
  renderExamCards(gridId, catId);
}
function renderExamGrid(screenId) {
  if (screenId === 'screen-home') {
    renderCategoryTabs('catTabs', 'examGridSection');
    renderExamCards('examGridSection', appState.currentCat);
  } else {
    renderCategoryTabs('catTabsExams', 'examGridExams');
    renderExamCards('examGridExams', appState.currentCat);
  }
}
function renderExamCards(containerId, cat) {
  const cont = document.getElementById(containerId);
  if (!cont) return;
  const exams = cat === 'all' ? ALL_EXAMS : ALL_EXAMS.filter(e => e.cat === cat);
  const searchVal = document.getElementById('homeSearch')?.value?.toLowerCase() || '';
  const filtered = searchVal ? exams.filter(e => e.title.toLowerCase().includes(searchVal) || e.desc.toLowerCase().includes(searchVal)) : exams;

  const catLabel = EXAM_CATEGORIES.find(c => c.id === cat)?.label || 'All Exams';
  cont.innerHTML = `
    <div class="section-title">${catLabel} <span>${filtered.length} exams available</span></div>
    <div class="exam-grid">
      ${filtered.map(exam => `
        <div class="exam-card ${exam.cat}" onclick="openExamModal('${exam.id}')">
          <div class="lock-overlay">${appState.isPremium ? '🔓' : '🔒'}</div>
          <div class="exam-card-icon">${exam.icon}</div>
          <div class="exam-card-title">${exam.title}</div>
          <div class="exam-card-meta">
            <span class="badge badge-free">🆓 Free Preview</span>
            ${appState.isPremium ? '<span class="badge badge-premium">⭐ Premium Unlocked</span>' : '<span class="badge badge-premium">⭐ ₹2,000 Full Access</span>'}
            <span class="badge badge-questions">📝 ${exam.q.toLocaleString()} Q</span>
            ${exam.langs.map(l => `<span class="badge badge-lang">${l === 'en' ? '🇬🇧 EN' : l === 'hi' ? '🇮🇳 HI' : l === 'te' ? 'తె' : l === 'kn' ? 'ಕ' : l}</span>`).join('')}
          </div>
          <div class="exam-card-desc">${exam.desc}${exam.pyear ? ' • Previous Year Papers' : ''}</div>
        </div>
      `).join('')}
    </div>
  `;
}
function filterExams(val) {
  const gridId = document.getElementById('screen-home').classList.contains('active') ? 'examGridSection' : 'examGridExams';
  renderExamCards(gridId, appState.currentCat);
}

// ============================================================
// EXAM MODAL
// ============================================================
let currentModalExam = null;
let currentModalTab = 'free';
function openExamModal(examId) {
  currentModalExam = ALL_EXAMS.find(e => e.id === examId);
  if (!currentModalExam) return;
  appState.currentExam = currentModalExam;
  document.getElementById('examModalTitle').textContent = currentModalExam.title;
  document.getElementById('examModalMeta').textContent = `${currentModalExam.q.toLocaleString()} Questions • ${currentModalExam.pyear ? 'Prev Year Papers' : ''} • ${currentModalExam.langs.join(', ').toUpperCase()}`;
  examModalTab('free');
  document.getElementById('examModal').classList.add('open');
}
function examModalTab(tab, btn) {
  currentModalTab = tab;
  document.querySelectorAll('#examModal .tab-btn').forEach(b => b.classList.remove('active'));
  if (btn) btn.classList.add('active');
  else { const btns = document.querySelectorAll('#examModal .tab-btn'); btns[0]?.classList.add('active'); }
  
  const body = document.getElementById('examModalBody');
  if (tab === 'free') {
    body.innerHTML = `
      <div class="info-box">✅ 30 Free Questions available for every exam. No login required for preview.</div>
      <div style="margin-bottom:16px;">
        <div style="font-weight:700;margin-bottom:10px;">Select Test Mode:</div>
        <div style="display:grid;gap:10px;">
          <button class="btn btn-navy btn-full" onclick="startTest('${currentModalExam?.id}','free','practice')">🔍 Practice Mode (See answers after each Q)</button>
          <button class="btn btn-saffron btn-full" onclick="startTest('${currentModalExam?.id}','free','timed')">⏱️ Timed Mock Test (60 mins)</button>
        </div>
      </div>
    `;
  } else if (tab === 'pyq') {
    if (!appState.isPremium) {
      body.innerHTML = `
        <div class="info-box">🔒 Previous Year Questions require Premium Access.</div>
        <div style="text-align:center;padding:20px;">
          <div style="font-size:32px;margin-bottom:12px;">📅</div>
          <div style="font-weight:700;font-size:16px;margin-bottom:8px;">10+ Years of Previous Papers</div>
          <div style="color:var(--text-light);font-size:14px;margin-bottom:20px;">Access solved papers from 2014 to 2024 with detailed explanations</div>
          <button class="btn btn-saffron btn-lg" onclick="closeModal('examModal');showPaymentScreen()">Unlock for ₹2,000 Lifetime</button>
        </div>
      `;
    } else {
      body.innerHTML = `
        <div style="display:grid;gap:10px;">
          ${["2024","2023","2022","2021","2020","2019","2018","2017","2016","2015"].map(yr =>
            `<button class="btn" style="background:var(--surface2);color:var(--navy);text-align:left;border:2px solid var(--border);" onclick="startTest('${currentModalExam?.id}','pyq','${yr}')">📅 ${yr} Paper – 100 Questions</button>`
          ).join('')}
        </div>
      `;
    }
  } else if (tab === 'important') {
    if (!appState.isPremium) {
      body.innerHTML = `
        <div class="info-box">🔒 Important & Expected Questions require Premium Access.</div>
        <div style="text-align:center;padding:20px;">
          <div style="font-size:32px;margin-bottom:12px;">⭐</div>
          <div style="font-weight:700;font-size:16px;margin-bottom:8px;">Most Important & Expected Questions</div>
          <div style="color:var(--text-light);font-size:14px;margin-bottom:20px;">Curated by experts — highest probability questions for upcoming exams</div>
          <button class="btn btn-saffron btn-lg" onclick="closeModal('examModal');showPaymentScreen()">Unlock for ₹2,000 Lifetime</button>
        </div>
      `;
    } else {
      body.innerHTML = `
        <div style="display:grid;gap:10px;">
          <button class="btn btn-saffron btn-full" onclick="startTest('${currentModalExam?.id}','important','all')">⭐ Most Important 100 Questions</button>
          <button class="btn btn-navy btn-full" onclick="startTest('${currentModalExam?.id}','expected','all')">🎯 Expected Questions 2024-25</button>
          <button class="btn btn-green btn-full" onclick="startTest('${currentModalExam?.id}','revision','all')">🔄 Rapid Revision – 50 Questions</button>
        </div>
      `;
    }
  } else if (tab === 'fulltest') {
    if (!appState.isPremium) {
      body.innerHTML = `
        <div class="info-box">🔒 Full-Length Mock Tests require Premium Access.</div>
        <div style="text-align:center;padding:20px;">
          <div style="font-size:32px;margin-bottom:12px;">📝</div>
          <div style="font-weight:700;font-size:16px;margin-bottom:8px;">Full-Length Mock Tests</div>
          <div style="color:var(--text-light);font-size:14px;margin-bottom:20px;">Actual exam pattern, All India Rank, detailed performance analysis</div>
          <button class="btn btn-saffron btn-lg" onclick="closeModal('examModal');showPaymentScreen()">Unlock for ₹2,000 Lifetime</button>
        </div>
      `;
    } else {
      body.innerHTML = `
        <div style="display:grid;gap:10px;">
          <button class="btn btn-navy btn-full" onclick="startTest('${currentModalExam?.id}','full','100')">📝 Full Mock Test – 100 Questions (2 hrs)</button>
          <button class="btn btn-saffron btn-full" onclick="startTest('${currentModalExam?.id}','full','50')">📝 Mini Mock – 50 Questions (1 hr)</button>
          <button class="btn btn-green btn-full" onclick="startTest('${currentModalExam?.id}','full','200')">📝 Grand Test – 200 Questions (3 hrs)</button>
        </div>
      `;
    }
  }
}
function closeModal(id) { document.getElementById(id).classList.remove('open'); }

// ============================================================
// MOCK TEST ENGINE
// ============================================================
function startTest(examId, type, subType) {
  closeModal('examModal');
  const exam = ALL_EXAMS.find(e => e.id === examId);
  if (!exam) return;
  
  appState.currentExam = exam;
  appState.testType = type;
  cheatCount = 0;
  
  let questions = getSampleQuestions(examId, type);
  // In production: load from Firestore based on type, subType, lang
  let count = type === 'free' ? 10 : type === 'full' ? parseInt(subType) || 100 : 10;
  // Repeat/sample questions to fill count (demo mode)
  while (questions.length < count) questions = [...questions, ...getSampleQuestions(examId, type)];
  questions = questions.slice(0, Math.min(count, questions.length));
  
  const timeMinutes = type === 'practice' ? 0 : (type === 'free' && subType === 'timed') ? 20 : count * 1.2;
  
  appState.currentTest = {
    questions, answers: new Array(questions.length).fill(-1),
    marked: new Array(questions.length).fill(false),
    current: 0, isPractice: (subType === 'practice'),
    timeLeft: Math.round(timeMinutes * 60), timer: null,
    examId, type, subType, startTime: Date.now()
  };
  
  testActive = true;
  showScreen('screen-test');
  document.getElementById('testTitle').textContent = exam.title;
  document.getElementById('testSubtitle').textContent = type === 'free' ? 'Free Preview Test' : type === 'pyq' ? `Previous Year ${subType}` : type === 'important' ? 'Important Questions' : 'Full Mock Test';
  document.getElementById('totalQNum').textContent = questions.length;
  
  buildPalette();
  renderQuestion(0);
  
  if (appState.currentTest.timeLeft > 0) startTimer();
  else document.getElementById('testTimer').textContent = 'Practice';
}
function buildPalette() {
  const pg = document.getElementById('paletteGrid');
  const t = appState.currentTest;
  pg.innerHTML = t.questions.map((q, i) => {
    let cls = 'unanswered';
    if (t.answers[i] !== -1) cls = 'answered';
    if (t.marked[i]) cls = 'marked';
    if (i === t.current) cls += ' current';
    return `<div class="palette-num ${cls}" onclick="jumpToQuestion(${i})">${i+1}</div>`;
  }).join('');
}
function renderQuestion(idx) {
  const t = appState.currentTest;
  const q = t.questions[idx];
  t.current = idx;
  document.getElementById('currentQNum').textContent = idx + 1;
  document.getElementById('qNum').textContent = `Question ${idx+1} of ${t.questions.length}${q.year ? ` • Year: ${q.year}` : ''}`;
  document.getElementById('questionText').textContent = q.q;
  document.getElementById('progressFill').style.width = `${((idx+1)/t.questions.length)*100}%`;
  
  const opts = document.getElementById('optionsList');
  const answered = t.answers[idx] !== -1;
  opts.innerHTML = q.opts.map((opt, oi) => {
    let cls = '';
    if (answered || t.isPractice) {
      if (oi === q.ans) cls = 'correct';
      else if (oi === t.answers[idx]) cls = 'wrong';
    } else if (oi === t.answers[idx]) cls = 'selected';
    return `<div class="option-item ${cls}" onclick="selectAnswer(${idx},${oi})">
      <div class="option-letter">${['A','B','C','D'][oi]}</div>
      <div>${opt}</div>
    </div>`;
  }).join('');
  
  const exp = document.getElementById('explanation');
  if ((answered || t.isPractice) && q.exp) {
    exp.className = 'explanation visible';
    exp.innerHTML = `<strong>💡 Explanation:</strong> ${q.exp}`;
  } else { exp.className = 'explanation'; }
  
  buildPalette();
}
function selectAnswer(qIdx, optIdx) {
  const t = appState.currentTest;
  if (t.answers[qIdx] !== -1 && !t.isPractice) return;
  t.answers[qIdx] = optIdx;
  renderQuestion(qIdx);
}
function nextQuestion() {
  const t = appState.currentTest;
  if (t.current < t.questions.length - 1) renderQuestion(t.current + 1);
  else showToast("Last question! Submit when ready.");
}
function prevQuestion() {
  const t = appState.currentTest;
  if (t.current > 0) renderQuestion(t.current - 1);
}
function jumpToQuestion(idx) { renderQuestion(idx); }
function markForReview() {
  const t = appState.currentTest;
  t.marked[t.current] = !t.marked[t.current];
  buildPalette();
  showToast(t.marked[t.current] ? "🔖 Marked for review" : "Review mark removed");
}
function startTimer() {
  const t = appState.currentTest;
  t.timer = setInterval(() => {
    t.timeLeft--;
    const m = Math.floor(t.timeLeft / 60), s = t.timeLeft % 60;
    const timerEl = document.getElementById('testTimer');
    timerEl.textContent = `${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')}`;
    timerEl.className = t.timeLeft < 300 ? 'timer warning' : 'timer';
    if (t.timeLeft <= 0) { clearInterval(t.timer); endTest(); }
  }, 1000);
}
function endTest() {
  testActive = false;
  const t = appState.currentTest;
  if (t.timer) clearInterval(t.timer);
  
  let correct = 0, wrong = 0, skipped = 0;
  t.questions.forEach((q, i) => {
    if (t.answers[i] === -1) skipped++;
    else if (t.answers[i] === q.ans) correct++;
    else wrong++;
  });
  const pct = Math.round((correct / t.questions.length) * 100);
  const timeTaken = Math.round((Date.now() - t.startTime) / 1000);
  
  // Save to Firestore
  if (appState.currentUser) {
    db.collection("testResults").add({
      userId: appState.currentUser.uid, examId: t.examId,
      correct, wrong, skipped, total: t.questions.length, percentage: pct,
      timeTaken, type: t.type, timestamp: firebase.firestore.FieldValue.serverTimestamp()
    }).catch(() => {});
  }
  
  showScreen('screen-result');
  const scoreEl = document.getElementById('resultScore');
  scoreEl.textContent = `${pct}%`;
  scoreEl.className = `result-score ${pct >= 70 ? 'excellent' : pct >= 40 ? 'good' : 'poor'}`;
  document.getElementById('resultLabel').textContent = pct >= 70 ? '🎉 Excellent! Great job!' : pct >= 40 ? '👍 Good effort! Keep practicing!' : '💪 Keep practicing! You can do it!';
  document.getElementById('resCorrect').textContent = correct;
  document.getElementById('resWrong').textContent = wrong;
  document.getElementById('resSkipped').textContent = skipped;
  document.getElementById('scoreBreakdown').innerHTML = `
    <div style="display:flex;justify-content:space-between;margin-bottom:6px;"><span>Correct (×4 marks)</span><span style="color:var(--green);font-weight:700;">+${correct*4}</span></div>
    <div style="display:flex;justify-content:space-between;margin-bottom:6px;"><span>Wrong (×-1 mark)</span><span style="color:#e53935;font-weight:700;">-${wrong}</span></div>
    <div style="display:flex;justify-content:space-between;font-weight:700;border-top:1px solid var(--border);padding-top:6px;margin-top:6px;"><span>Net Score</span><span>${correct*4 - wrong} / ${t.questions.length*4}</span></div>
    <div style="display:flex;justify-content:space-between;margin-top:4px;color:var(--text-light);font-size:13px;"><span>Time Taken</span><span>${Math.floor(timeTaken/60)}m ${timeTaken%60}s</span></div>
  `;
}
function retakeTest() { startTest(appState.currentExam?.id, appState.testType, 'timed'); }
function reviewAnswers() {
  const t = appState.currentTest;
  t.isPractice = true;
  showScreen('screen-test');
  testActive = false;
  document.getElementById('testTimer').textContent = 'Review Mode';
  renderQuestion(0);
}

// ============================================================
// AUTH
// ============================================================
function loginUser() {
  const email = document.getElementById('loginEmail').value.trim();
  const pass = document.getElementById('loginPassword').value;
  if (!email || !pass) { showToast("Please fill email and password"); return; }
  auth.signInWithEmailAndPassword(email, pass)
    .then(() => { showToast("✅ Login successful!"); })
    .catch(e => showToast("❌ " + e.message));
}
function loginGoogle() {
  const provider = new firebase.auth.GoogleAuthProvider();
  auth.signInWithPopup(provider).catch(e => showToast("❌ " + e.message));
}
function registerUser() {
  const name = document.getElementById('regName').value.trim();
  const email = document.getElementById('regEmail').value.trim();
  const mobile = document.getElementById('regMobile').value.trim();
  const state = document.getElementById('regState').value;
  const pass = document.getElementById('regPassword').value;
  const pass2 = document.getElementById('regPassword2').value;
  if (!name || !email || !mobile || !state || !pass) { showToast("Please fill all required fields"); return; }
  if (pass !== pass2) { showToast(
