---
marp: true
theme: default
size: 16:9
paginate: false
title: "Orientarsi a Parigi — Guida interattiva per la 3ª media"
description: "Presentazione interattiva su Rive Droite, Rive Gauche, Île de la Cité e Île Saint-Louis"
---

<style>
@import url('https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,600;9..144,700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap');
:root {
  --navy: #14233C;
  --navy-soft: #1F3559;
  --cream: #FBF8F1;
  --card: #FFFFFF;
  --line: #E6DFD3;
  --ink: #1E293B;
  --muted: #5A6577;
  --seine: #2B84C7;
  --seine-light: #D9ECF9;
  --droite: #D94E41;
  --droite-bg: #FCEAE8;
  --gauche: #1D8A72;
  --gauche-bg: #E3F4F0;
  --cite: #6D4CC2;
  --cite-bg: #EEE9FA;
  --stlouis: #C98A14;
  --stlouis-bg: #FCF2DC;
}
section {
  width: 1280px;
  height: 720px;
  padding: 36px 52px 34px 52px;
  box-sizing: border-box;
  font-family: 'Plus Jakarta Sans', 'Segoe UI', system-ui, -apple-system, sans-serif;
  background: var(--cream);
  color: var(--ink);
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  overflow: hidden;
  font-size: 18px;
  line-height: 1.4;
}
section.hero {
  background: radial-gradient(circle at 82% 28%, #213B66 0%, #14233C 62%);
  color: #FFFFFF;
  padding: 52px 64px;
  justify-content: space-between;
}
section h1, section h2, section h3, section p {
  margin: 0;
  padding: 0;
}
section::after {
  display: none;
}
.hero-grid {
  display: grid;
  grid-template-columns: 1.25fr 0.95fr;
  gap: 36px;
  align-items: center;
  flex: 1;
}
.eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  padding: 6px 14px;
  border-radius: 999px;
  background: rgba(227, 178, 60, 0.18);
  color: #F4CE6A;
  border: 1px solid rgba(244, 206, 106, 0.45);
  margin-bottom: 18px;
}
.hero-title {
  font-family: 'Fraunces', Georgia, serif;
  font-size: 72px;
  line-height: 1.02;
  font-weight: 700;
  color: #FFFFFF;
  letter-spacing: -0.02em;
}
.hero-sub {
  margin-top: 20px;
  font-size: 24px;
  line-height: 1.42;
  color: #D5E0F0;
  max-width: 600px;
}
.hero-pills {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 28px;
}
.zpill {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 15px;
  border-radius: 999px;
  font-size: 15px;
  font-weight: 700;
  background: rgba(255,255,255,0.1);
  color: #FFFFFF;
  border: 1px solid rgba(255,255,255,0.22);
}
.zdot {
  width: 11px;
  height: 11px;
  border-radius: 50%;
  display: inline-block;
  flex-shrink: 0;
}
.hero-cta-row {
  display: flex;
  align-items: center;
  gap: 20px;
  margin-top: 32px;
}
.btn-primary {
  background: #E3B23C;
  color: #14233C;
  border: none;
  border-radius: 14px;
  padding: 14px 28px;
  font-size: 19px;
  font-weight: 800;
  cursor: pointer;
  font-family: inherit;
  box-shadow: 0 10px 24px rgba(0,0,0,0.22);
  transition: transform 0.15s ease, background 0.15s ease;
}
.btn-primary:hover {
  transform: translateY(-2px);
  background: #F0C454;
}
.hero-hint {
  font-size: 15px;
  color: #B4C4DC;
}
.hero-art {
  background: rgba(255,255,255,0.06);
  border: 1px solid rgba(255,255,255,0.14);
  border-radius: 26px;
  padding: 20px;
  box-shadow: 0 18px 40px rgba(0,0,0,0.24);
}
.hero-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 14px;
  color: #9FB1CC;
  border-top: 1px solid rgba(255,255,255,0.14);
  padding-top: 14px;
}
/* Slide header */
.s-head {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 20px;
  padding-bottom: 14px;
  border-bottom: 2px solid var(--line);
  margin-bottom: 20px;
}
.s-kicker {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 13px;
  font-weight: 800;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  padding: 4px 12px;
  border-radius: 999px;
  margin-bottom: 6px;
}
.s-title {
  font-family: 'Fraunces', Georgia, serif;
  font-size: 38px;
  line-height: 1.08;
  font-weight: 700;
  color: var(--navy);
}
.s-sub {
  font-size: 17px;
  color: var(--muted);
  margin-top: 4px;
}
.s-tools {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-shrink: 0;
}
.mini-locator {
  background: var(--card);
  border: 1.5px solid var(--line);
  border-radius: 12px;
  padding: 4px 8px;
  display: flex;
  align-items: center;
  gap: 6px;
}
.btn-back {
  background: var(--card);
  color: var(--navy);
  border: 1.5px solid #D3C9B8;
  border-radius: 10px;
  padding: 8px 14px;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  font-family: inherit;
  transition: all 0.15s ease;
}
.btn-back:hover {
  background: var(--navy);
  color: #FFFFFF;
  border-color: var(--navy);
}
.page-num {
  font-size: 13px;
  font-weight: 700;
  color: var(--muted);
  background: #EFEADF;
  padding: 6px 10px;
  border-radius: 8px;
}
.s-foot {
  margin-top: auto;
  padding-top: 10px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 13px;
  color: var(--muted);
}
/* Slide 2: River trick */
.trick-layout {
  display: grid;
  grid-template-columns: 1.38fr 0.82fr;
  gap: 24px;
  flex: 1;
  min-height: 0;
}
.panel {
  background: var(--card);
  border: 1.5px solid var(--line);
  border-radius: 20px;
  padding: 18px 20px;
  box-shadow: 0 6px 18px rgba(20,35,60,0.05);
}
.trick-svg-wrap {
  display: flex;
  flex-direction: column;
  gap: 12px;
  justify-content: center;
}
.toggle-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}
.toggle-btn {
  padding: 11px 14px;
  border-radius: 12px;
  border: 2px solid var(--line);
  background: #F6F2EA;
  color: var(--navy);
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  font-family: inherit;
  transition: all 0.18s ease;
  text-align: center;
}
.toggle-btn.active {
  background: var(--navy);
  color: #FFFFFF;
  border-color: var(--navy);
  box-shadow: 0 6px 14px rgba(20,35,60,0.18);
}
.toggle-btn.warn-active {
  background: #B9432B;
  color: #FFFFFF;
  border-color: #B9432B;
}
.river-status {
  border-radius: 16px;
  padding: 16px 18px;
  font-size: 16px;
  line-height: 1.42;
  transition: all 0.2s ease;
}
.river-status.ok {
  background: #E3F4F0;
  border: 2px solid #75C4B2;
  color: #124B3E;
}
.river-status.warn {
  background: #FCEAE8;
  border: 2px solid #E3958C;
  color: #7D261D;
}
.hand-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  margin-top: 12px;
}
.hand-card {
  border-radius: 14px;
  padding: 12px 14px;
  border: 1.5px solid var(--line);
  background: #FBF9F4;
}
.hand-label {
  font-size: 12px;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: var(--muted);
}
.hand-value {
  font-size: 19px;
  font-weight: 800;
  margin-top: 3px;
}
.memory-box {
  margin-top: 12px;
  background: #FFF7DF;
  border: 1.5px dashed #C98A14;
  border-radius: 14px;
  padding: 12px 14px;
  font-size: 15px;
  color: #5C3D07;
}
@keyframes flowDash {
  to { stroke-dashoffset: -48; }
}
.seine-flow {
  stroke-dasharray: 12 12;
  animation: flowDash 1.6s linear infinite;
}
/* Slide 3: Interactive map */
.map-layout {
  display: grid;
  grid-template-columns: 1.45fr 0.85fr;
  gap: 22px;
  flex: 1;
  min-height: 0;
}
.map-panel {
  background: #EEF4F9;
  border: 1.5px solid #CFE0EE;
  border-radius: 20px;
  padding: 10px;
  position: relative;
  display: flex;
  flex-direction: column;
  justify-content: center;
}
.map-zone {
  cursor: pointer;
  transition: opacity 0.18s ease, filter 0.18s ease, stroke-width 0.18s ease;
}
.map-zone:hover {
  filter: brightness(0.95);
}
.map-zone.selected {
  stroke: #14233C !important;
  stroke-width: 3.5 !important;
}
.zone-selector {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
  margin-bottom: 12px;
}
.zsel-btn {
  border: 2px solid var(--line);
  background: #FFFFFF;
  border-radius: 11px;
  padding: 8px 10px;
  font-size: 13px;
  font-weight: 800;
  cursor: pointer;
  font-family: inherit;
  display: flex;
  align-items: center;
  gap: 7px;
  color: var(--ink);
  transition: all 0.15s ease;
}
.zsel-btn.active {
  color: #FFFFFF;
  border-color: transparent;
}
.map-info {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  flex: 1;
}
.info-tag {
  display: inline-block;
  font-size: 12px;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  padding: 4px 10px;
  border-radius: 999px;
  margin-bottom: 8px;
}
.info-title {
  font-family: 'Fraunces', Georgia, serif;
  font-size: 30px;
  color: var(--navy);
  margin-bottom: 8px;
}
.info-desc {
  font-size: 16px;
  color: var(--ink);
  line-height: 1.45;
  margin-bottom: 12px;
}
.info-list {
  margin: 0;
  padding-left: 18px;
  font-size: 15px;
  color: #334155;
  display: grid;
  gap: 5px;
}
.info-go {
  margin-top: 14px;
  width: 100%;
  border: none;
  border-radius: 12px;
  padding: 12px 16px;
  font-size: 16px;
  font-weight: 800;
  color: #FFFFFF;
  cursor: pointer;
  font-family: inherit;
  transition: transform 0.15s ease, opacity 0.15s ease;
}
.info-go:hover {
  transform: translateY(-1px);
  opacity: 0.94;
}
/* Flip cards for zones */
.cards-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 18px;
  flex: 1;
  min-height: 0;
}
.flip-card {
  perspective: 1100px;
  cursor: pointer;
  height: 218px;
  user-select: none;
}
.flip-inner {
  position: relative;
  width: 100%;
  height: 100%;
  transition: transform 0.5s cubic-bezier(0.22, 0.85, 0.34, 1);
  transform-style: preserve-3d;
}
.flip-card.flipped .flip-inner {
  transform: rotateY(180deg);
}
.flip-face {
  position: absolute;
  inset: 0;
  backface-visibility: hidden;
  -webkit-backface-visibility: hidden;
  border-radius: 20px;
  padding: 22px 24px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  border: 2px solid var(--line);
  box-shadow: 0 8px 20px rgba(20,35,60,0.06);
}
.flip-front {
  background: #FFFFFF;
}
.flip-back {
  transform: rotateY(180deg);
  color: #FFFFFF;
  border-color: transparent;
}
.fc-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.fc-icon {
  font-size: 32px;
  line-height: 1;
}
.fc-badge {
  font-size: 12px;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  padding: 4px 10px;
  border-radius: 999px;
}
.fc-title {
  font-family: 'Fraunces', Georgia, serif;
  font-size: 27px;
  color: var(--navy);
  line-height: 1.12;
  margin-top: 8px;
}
.fc-teaser {
  font-size: 16px;
  color: var(--muted);
  margin-top: 6px;
}
.fc-cta {
  font-size: 13px;
  font-weight: 700;
  color: var(--navy);
  display: inline-flex;
  align-items: center;
  gap: 6px;
  opacity: 0.78;
}
.fc-back-title {
  font-size: 13px;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  opacity: 0.88;
}
.fc-back-text {
  font-size: 18px;
  line-height: 1.42;
  font-weight: 500;
}
.fc-back-hint {
  font-size: 13px;
  opacity: 0.85;
  font-weight: 700;
}
.zone-strip {
  margin-top: 12px;
  padding: 10px 16px;
  border-radius: 12px;
  font-size: 15px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
/* Slide 10: Arrondissements */
.arr-layout {
  display: grid;
  grid-template-columns: 1.18fr 0.92fr;
  gap: 24px;
  flex: 1;
  min-height: 0;
}
.arr-btns {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 14px;
}
.arr-btn {
  padding: 9px 14px;
  border-radius: 11px;
  border: 2px solid var(--line);
  background: #FFFFFF;
  color: var(--navy);
  font-size: 15px;
  font-weight: 800;
  cursor: pointer;
  font-family: inherit;
  transition: all 0.15s ease;
}
.arr-btn.active {
  background: var(--navy);
  color: #FFFFFF;
  border-color: var(--navy);
}
.arr-node {
  cursor: pointer;
  transition: transform 0.15s ease, fill 0.15s ease;
}
.arr-detail {
  background: #FFFFFF;
  border: 1.5px solid var(--line);
  border-radius: 18px;
  padding: 20px 22px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}
/* Slide 11: Filter explorer */
.filter-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 12px;
}
.filter-pills {
  display: flex;
  flex-wrap: wrap;
  gap: 9px;
}
.f-btn {
  padding: 9px 16px;
  border-radius: 999px;
  border: 2px solid var(--line);
  background: #FFFFFF;
  color: var(--navy);
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
  font-family: inherit;
  transition: all 0.16s ease;
}
.f-btn.active {
  background: var(--navy);
  color: #FFFFFF;
  border-color: var(--navy);
}
.f-count {
  font-size: 15px;
  font-weight: 700;
  color: var(--navy);
  background: #EFEADF;
  padding: 8px 14px;
  border-radius: 999px;
  white-space: nowrap;
}
.exp-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 14px;
  flex: 1;
  min-height: 0;
  margin-bottom: 10px;
}
.exp-col {
  background: #FFFFFF;
  border: 2px solid var(--line);
  border-radius: 16px;
  padding: 12px 13px;
  display: flex;
  flex-direction: column;
  gap: 7px;
  min-height: 0;
}
.exp-col-head {
  font-family: 'Fraunces', Georgia, serif;
  font-size: 19px;
  font-weight: 700;
  padding-bottom: 5px;
  border-bottom: 2.5px solid var(--line);
}
.exp-col-sub {
  font-size: 11px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: var(--muted);
  margin-top: -3px;
}
.exp-item {
  border-radius: 10px;
  padding: 7px 10px;
  background: #FBF9F4;
  border: 1.5px solid var(--line);
  transition: all 0.2s ease;
}
.exp-item strong {
  display: block;
  font-size: 14px;
  line-height: 1.22;
  color: var(--navy);
}
.exp-item span {
  display: block;
  font-size: 11.5px;
  line-height: 1.2;
  color: var(--muted);
  margin-top: 2px;
}
.exp-item.dim {
  opacity: 0.24;
  transform: scale(0.97);
}
.exp-item.hit {
  background: #FFFFFF;
  box-shadow: 0 5px 14px rgba(20,35,60,0.09);
  border-width: 2px;
}
/* Slide 12: Quiz */
.quiz-box {
  background: #FFFFFF;
  border: 2px solid var(--line);
  border-radius: 24px;
  padding: 26px 32px;
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  box-shadow: 0 10px 26px rgba(20,35,60,0.06);
}
.quiz-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
}
.quiz-progress-wrap {
  flex: 1;
  height: 10px;
  background: #ECE6DA;
  border-radius: 999px;
  overflow: hidden;
}
.quiz-progress-bar {
  height: 100%;
  background: var(--navy);
  width: 10%;
  transition: width 0.3s ease;
}
.quiz-score {
  font-size: 16px;
  font-weight: 800;
  color: var(--navy);
  background: #FFF3CF;
  border: 1.5px solid #E3B23C;
  padding: 6px 14px;
  border-radius: 999px;
}
.quiz-question {
  text-align: center;
  padding: 12px 10px;
}
.quiz-qnum {
  font-size: 13px;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--muted);
}
.quiz-monument {
  font-family: 'Fraunces', Georgia, serif;
  font-size: 46px;
  color: var(--navy);
  margin: 6px 0 8px 0;
  line-height: 1.08;
}
.quiz-clue {
  font-size: 19px;
  color: var(--muted);
}
.quiz-options {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 14px;
  margin-top: 8px;
}
.q-opt {
  border: 2.5px solid var(--line);
  background: #FBF9F4;
  border-radius: 16px;
  padding: 16px 12px;
  font-size: 17px;
  font-weight: 800;
  cursor: pointer;
  font-family: inherit;
  color: var(--navy);
  transition: all 0.16s ease;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
}
.q-opt:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 8px 18px rgba(20,35,60,0.1);
}
.q-opt.correct {
  background: #E3F4F0 !important;
  border-color: #1D8A72 !important;
  color: #0F5243 !important;
}
.q-opt.wrong {
  background: #FCEAE8 !important;
  border-color: #D94E41 !important;
  color: #84231A !important;
}
.q-opt:disabled {
  cursor: default;
}
.quiz-feedback {
  min-height: 58px;
  border-radius: 14px;
  padding: 12px 18px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  font-size: 16px;
  background: #F6F2EA;
  border: 1.5px solid var(--line);
}
.quiz-feedback.ok {
  background: #E3F4F0;
  border-color: #75C4B2;
  color: #10493C;
}
.quiz-feedback.bad {
  background: #FCEAE8;
  border-color: #E3958C;
  color: #7D261D;
}
.btn-next {
  background: var(--navy);
  color: #FFFFFF;
  border: none;
  border-radius: 12px;
  padding: 11px 22px;
  font-size: 16px;
  font-weight: 800;
  cursor: pointer;
  font-family: inherit;
  white-space: nowrap;
}
.btn-next:disabled {
  opacity: 0.35;
  cursor: not-allowed;
}
.quiz-end {
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 12px;
  flex: 1;
}
.quiz-end-score {
  font-family: 'Fraunces', Georgia, serif;
  font-size: 72px;
  color: var(--navy);
  line-height: 1;
}
/* Helpers for colors */
.c-droite { color: var(--droite); }
.c-gauche { color: var(--gauche); }
.c-cite { color: var(--cite); }
.c-stlouis { color: var(--stlouis); }
.bg-droite { background: var(--droite); }
.bg-gauche { background: var(--gauche); }
.bg-cite { background: var(--cite); }
.bg-stlouis { background: var(--stlouis); }
.soft-droite { background: var(--droite-bg); color: #962E24; }
.soft-gauche { background: var(--gauche-bg); color: #115E4D; }
.soft-cite { background: var(--cite-bg); color: #4A2E94; }
.soft-stlouis { background: var(--stlouis-bg); color: #8A5D07; }
</style>

<!-- _class: hero -->
<div class="hero-grid">
  <div>
    <div class="eyebrow">🧭 Geografia &amp; Cultura · 3ª Media</div>
    <h1 class="hero-title">Orientarsi<br>a Parigi</h1>
    <p class="hero-sub">Un viaggio interattivo tra le due rive della Senna, le isole storiche e i monumenti che rendono unica la capitale francese.</p>
    <div class="hero-pills">
      <span class="zpill"><span class="zdot bg-droite"></span>Rive Droite</span>
      <span class="zpill"><span class="zdot bg-gauche"></span>Rive Gauche</span>
      <span class="zpill"><span class="zdot bg-cite"></span>Île de la Cité</span>
      <span class="zpill"><span class="zdot bg-stlouis"></span>Île Saint-Louis</span>
    </div>
    <div class="hero-cta-row">
      <button type="button" class="btn-primary" onclick="goSlide(2, event)">Inizia il viaggio →</button>
      <span class="hero-hint">Usa le frecce ← → o clicca su mappe e card</span>
    </div>
  </div>
  <div class="hero-art">
    <svg viewBox="0 0 420 380" width="100%" height="340" aria-label="Illustrazione stilizzata di Parigi">
      <defs>
        <linearGradient id="seineGrad" x1="1" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="#4EB3F2"/>
          <stop offset="100%" stop-color="#2271B3"/>
        </linearGradient>
      </defs>
      <circle cx="325" cy="75" r="46" fill="#E3B23C" opacity="0.22"/>
      <circle cx="325" cy="75" r="28" fill="#E3B23C" opacity="0.85"/>
      <path d="M 105 245 L 122 175 L 129 102 L 132 58 L 135 102 L 142 175 L 159 245 Z" fill="none" stroke="#F4F1EA" stroke-width="4" stroke-linejoin="round"/>
      <line x1="112" y1="205" x2="152" y2="205" stroke="#F4F1EA" stroke-width="5"/>
      <line x1="120" y1="158" x2="144" y2="158" stroke="#F4F1EA" stroke-width="4"/>
      <line x1="126" y1="115" x2="138" y2="115" stroke="#F4F1EA" stroke-width="3"/>
      <path d="M 118 245 A 14 16 0 0 1 146 245" fill="none" stroke="#F4F1EA" stroke-width="3.5"/>
      <rect x="200" y="138" width="54" height="60" rx="6" fill="none" stroke="#F4F1EA" stroke-width="3.5" opacity="0.9"/>
      <path d="M 200 144 L 227 110 L 254 144" fill="none" stroke="#F4F1EA" stroke-width="3.5" opacity="0.9"/>
      <line x1="208" y1="140" x2="208" y2="96" stroke="#F4F1EA" stroke-width="3.5" opacity="0.9"/>
      <line x1="246" y1="140" x2="246" y2="96" stroke="#F4F1EA" stroke-width="3.5" opacity="0.9"/>
      <circle cx="227" cy="162" r="9" fill="none" stroke="#E3B23C" stroke-width="2.5"/>
      <rect x="295" y="160" width="66" height="44" rx="4" fill="none" stroke="#F4F1EA" stroke-width="3" opacity="0.8"/>
      <path d="M 317 204 L 317 180 A 11 11 0 0 1 339 180 L 339 204" fill="none" stroke="#F4F1EA" stroke-width="3" opacity="0.8"/>
      <path d="M 15 280 C 95 235, 165 305, 250 262 C 315 230, 360 250, 405 276" fill="none" stroke="url(#seineGrad)" stroke-width="36" stroke-linecap="round"/>
      <path d="M 380 262 C 340 245, 305 238, 250 262 C 170 298, 95 238, 30 272" fill="none" stroke="#FFFFFF" stroke-width="2.5" stroke-dasharray="8 10" opacity="0.65" class="seine-flow"/>
      <ellipse cx="228" cy="268" rx="34" ry="10" fill="#6D4CC2" stroke="#FFFFFF" stroke-width="2.5"/>
      <ellipse cx="290" cy="252" rx="22" ry="8" fill="#C98A14" stroke="#FFFFFF" stroke-width="2.5"/>
      <text x="150" y="330" text-anchor="middle" fill="#6CE0C4" font-family="Plus Jakarta Sans, sans-serif" font-size="14" font-weight="800">RIVE GAUCHE</text>
      <text x="310" y="330" text-anchor="middle" fill="#FF968B" font-family="Plus Jakarta Sans, sans-serif" font-size="14" font-weight="800">RIVE DROITE</text>
      <text x="212" y="358" text-anchor="middle" fill="#B4C4DC" font-family="Plus Jakarta Sans, sans-serif" font-size="12" font-weight="600">La Senna scorre sempre da Est → Ovest</text>
    </svg>
  </div>
</div>
<div class="hero-footer">
  <span>12 slide interattive · Mappa cliccabile, flip card, filtri e quiz finale</span>
  <span>Slide 1 / 12</span>
</div>

---

<div class="s-head">
  <div>
    <div class="s-kicker" style="background:#D9ECF9;color:#145687;">🧭 La regola d'oro</div>
    <h2 class="s-title">Il trucco della Senna</h2>
    <p class="s-sub">Come fanno i parigini a non confondere mai destra e sinistra?</p>
  </div>
  <div class="s-tools">
    <button type="button" class="btn-back" onclick="goSlide(3, event)">Mappa →</button>
    <span class="page-num">2 / 12</span>
  </div>
</div>
<div class="trick-layout">
  <div class="panel trick-svg-wrap">
    <svg viewBox="0 0 680 340" width="100%" height="310" aria-label="Schema interattivo della direzione della Senna">
      <rect x="0" y="0" width="680" height="340" rx="16" fill="#FBF9F4"/>
      <rect x="0" y="0" width="680" height="122" rx="16" fill="#FCEAE8"/>
      <rect x="0" y="218" width="680" height="122" rx="16" fill="#E3F4F0"/>
      <text x="340" y="42" text-anchor="middle" fill="#962E24" font-size="22" font-weight="800" font-family="Plus Jakarta Sans, sans-serif">RIVE DROITE · NORD</text>
      <text x="340" y="66" text-anchor="middle" fill="#962E24" font-size="14" font-weight="600" font-family="Plus Jakarta Sans, sans-serif">Louvre · Champs-Élysées · Montmartre</text>
      <text x="340" y="294" text-anchor="middle" fill="#115E4D" font-size="22" font-weight="800" font-family="Plus Jakarta Sans, sans-serif">RIVE GAUCHE · SUD</text>
      <text x="340" y="318" text-anchor="middle" fill="#115E4D" font-size="14" font-weight="600" font-family="Plus Jakarta Sans, sans-serif">Tour Eiffel · Quartiere Latino · Panthéon</text>
      <path d="M 10 170 C 180 148, 490 192, 670 170" fill="none" stroke="#2B84C7" stroke-width="64" stroke-linecap="butt"/>
      <path d="M 655 170 C 485 190, 185 150, 25 170" fill="none" stroke="#D9ECF9" stroke-width="4" class="seine-flow"/>
      <polygon points="18,170 42,156 42,184" fill="#FFFFFF"/>
      <rect x="26" y="132" width="118" height="24" rx="12" fill="#14233C"/>
      <text x="85" y="149" text-anchor="middle" fill="#FFFFFF" font-size="12" font-weight="800" font-family="Plus Jakarta Sans, sans-serif">← OVEST (foce)</text>
      <rect x="520" y="182" width="136" height="24" rx="12" fill="#14233C"/>
      <text x="588" y="199" text-anchor="middle" fill="#FFFFFF" font-size="12" font-weight="800" font-family="Plus Jakarta Sans, sans-serif">EST (sorgente) →</text>
      <g id="river-explorer" transform="translate(340, 170)" style="transition: transform 0.5s ease;">
        <circle cx="0" cy="0" r="24" fill="#E3B23C" stroke="#14233C" stroke-width="3.5"/>
        <polygon points="-38,0 -18,-12 -18,12" fill="#14233C"/>
        <circle cx="-8" cy="-6" r="2.6" fill="#14233C"/>
        <circle cx="-8" cy="6" r="2.6" fill="#14233C"/>
        <line x1="0" y1="-24" x2="0" y2="-56" stroke="#14233C" stroke-width="5" stroke-linecap="round"/>
        <circle cx="0" cy="-60" r="10" fill="#14233C"/>
        <line x1="0" y1="24" x2="0" y2="56" stroke="#14233C" stroke-width="5" stroke-linecap="round"/>
        <circle cx="0" cy="60" r="10" fill="#14233C"/>
      </g>
      <g id="label-top-hand">
        <rect x="358" y="84" width="150" height="26" rx="13" fill="#D94E41"/>
        <text id="label-top-text" x="433" y="102" text-anchor="middle" fill="#FFFFFF" font-size="12.5" font-weight="800" font-family="Plus Jakarta Sans, sans-serif">MANO DESTRA</text>
      </g>
      <g id="label-bot-hand">
        <rect x="358" y="228" width="150" height="26" rx="13" fill="#1D8A72"/>
        <text id="label-bot-text" x="433" y="246" text-anchor="middle" fill="#FFFFFF" font-size="12.5" font-weight="800" font-family="Plus Jakarta Sans, sans-serif">MANO SINISTRA</text>
      </g>
      <g transform="translate(612, 58)">
        <circle cx="0" cy="0" r="26" fill="#FFFFFF" stroke="#14233C" stroke-width="2"/>
        <polygon points="0,-20 -5,-3 5,-3" fill="#D94E41"/>
        <polygon points="0,20 -5,3 5,3" fill="#94A3B8"/>
        <text x="0" y="-29" text-anchor="middle" fill="#14233C" font-size="11" font-weight="800" font-family="Plus Jakarta Sans, sans-serif">N</text>
        <text x="0" y="38" text-anchor="middle" fill="#5A6577" font-size="11" font-weight="700" font-family="Plus Jakarta Sans, sans-serif">S</text>
        <text x="34" y="4" text-anchor="middle" fill="#5A6577" font-size="11" font-weight="700" font-family="Plus Jakarta Sans, sans-serif">E</text>
        <text x="-34" y="4" text-anchor="middle" fill="#5A6577" font-size="11" font-weight="700" font-family="Plus Jakarta Sans, sans-serif">O</text>
      </g>
    </svg>
    <div class="toggle-row">
      <button type="button" id="btn-face-west" class="toggle-btn active" onclick="setRiverView('west', event)">👀 Guarda la foce (Ovest)</button>
      <button type="button" id="btn-face-east" class="toggle-btn" onclick="setRiverView('east', event)">🔄 Guarda la sorgente (Est)</button>
    </div>
  </div>
  <div class="panel" style="display:flex;flex-direction:column;justify-content:space-between;">
    <div>
      <div id="river-status-box" class="river-status ok">
        <strong>✅ Regola ufficiale!</strong><br>
        Dai le spalle alla sorgente e guarda dove scorre l'acqua (verso <strong>Ovest</strong>). Ora la destra è il <strong>Nord</strong> e la sinistra è il <strong>Sud</strong>.
      </div>
      <div class="hand-grid">
        <div class="hand-card" style="border-top:4px solid #D94E41;">
          <div class="hand-label">Rive Droite (Nord)</div>
          <div id="hand-droite-text" class="hand-value c-droite">→ Destra</div>
        </div>
        <div class="hand-card" style="border-top:4px solid #1D8A72;">
          <div class="hand-label">Rive Gauche (Sud)</div>
          <div id="hand-gauche-text" class="hand-value c-gauche">← Sinistra</div>
        </div>
      </div>
      <div class="memory-box">
        <strong>💡 Trucco lampo per ricordare:</strong><br>
        Su una cartina con il <strong>Nord in alto</strong>, <em>Rive Droite</em> sta <strong>sopra</strong> il fiume e <em>Rive Gauche</em> sta <strong>sotto</strong>!
      </div>
    </div>
    <p style="font-size:14px;color:#5A6577;margin-top:12px;">Prova a cliccare il pulsante <strong>"Guarda la sorgente"</strong> per vedere perché è facile confondersi se non segui la corrente.</p>
  </div>
</div>
<div class="s-foot">
  <span>Fiume: La Senna (<em>la Seine</em>), sfocia nella Manica</span>
  <span>Usa i pulsanti sotto la mappa per provare</span>
</div>

---

<div class="s-head">
  <div>
    <div class="s-kicker" style="background:#EFEADF;color:#14233C;">🗺️ Mappa interattiva</div>
    <h2 class="s-title">Le 4 zone di Parigi</h2>
    <p class="s-sub">Clicca direttamente su una zona della mappa per scoprire carattere e monumenti.</p>
  </div>
  <div class="s-tools">
    <button type="button" class="btn-back" onclick="goSlide(11, event)">Filtri</button>
    <button type="button" class="btn-back" onclick="goSlide(12, event)">Quiz</button>
    <span class="page-num">3 / 12</span>
  </div>
</div>
<div class="map-layout">
  <div class="map-panel">
    <svg viewBox="0 0 740 460" width="100%" height="425" aria-label="Mappa schematica interattiva di Parigi">
      <defs>
        <clipPath id="parisMapClip"><rect x="18" y="18" width="704" height="424" rx="12"/></clipPath>
      </defs>
      <rect x="0" y="0" width="740" height="460" rx="16" fill="#E6EEF5"/>
      <g clip-path="url(#parisMapClip)">
      <!-- Rive Droite (North) -->
      <path id="mz-droite" class="map-zone selected" onclick="selectZone('droite', event)" d="M 18 18 L 722 18 L 722 332 C 660 282, 588 225, 502 222 C 420 219, 340 202, 245 206 C 155 210, 78 265, 18 332 Z" fill="#F9D9D5" stroke="#D94E41" stroke-width="2.5"/>
      <!-- Rive Gauche (South) -->
      <path id="mz-gauche" class="map-zone" onclick="selectZone('gauche', event)" d="M 18 378 C 85 308, 160 258, 250 254 C 345 250, 425 270, 508 272 C 588 275, 658 328, 722 384 L 722 442 L 18 442 Z" fill="#D2EFE8" stroke="#1D8A72" stroke-width="2.5"/>
      <!-- Seine water -->
      <path d="M 12 355 C 82 286, 158 234, 248 230 C 342 226, 422 246, 505 247 C 588 248, 658 302, 728 358" fill="none" stroke="#2B84C7" stroke-width="50" stroke-linecap="round"/>
      <path d="M 712 346 C 646 294, 580 248, 504 247 C 422 246, 342 226, 248 230 C 160 234, 86 284, 26 344" fill="none" stroke="#D9ECF9" stroke-width="3" class="seine-flow"/>
      </g>
      <!-- Zone labels -->
      <text x="155" y="64" fill="#962E24" font-size="22" font-weight="800" font-family="Plus Jakarta Sans, sans-serif" pointer-events="none">RIVE DROITE</text>
      <text x="155" y="84" fill="#962E24" font-size="13" font-weight="700" font-family="Plus Jakarta Sans, sans-serif" pointer-events="none">NORD · Arte, boulevard &amp; shopping</text>
      <text x="370" y="422" text-anchor="middle" fill="#115E4D" font-size="22" font-weight="800" font-family="Plus Jakarta Sans, sans-serif" pointer-events="none">RIVE GAUCHE</text>
      <text x="370" y="401" text-anchor="middle" fill="#115E4D" font-size="13" font-weight="700" font-family="Plus Jakarta Sans, sans-serif" pointer-events="none">SUD · Simboli, università &amp; parchi</text>
      <!-- Landmark pins Rive Droite -->
      <g pointer-events="none" font-family="Plus Jakarta Sans, sans-serif" font-size="11.5" font-weight="700" fill="#5D1C16">
        <circle cx="430" cy="64" r="6" fill="#D94E41" stroke="#fff" stroke-width="2"/><text x="441" y="68">Montmartre / Sacré-Cœur</text>
        <circle cx="170" cy="128" r="6" fill="#D94E41" stroke="#fff" stroke-width="2"/><text x="181" y="132">Arc de Triomphe</text>
        <circle cx="315" cy="126" r="6" fill="#D94E41" stroke="#fff" stroke-width="2"/><text x="326" y="130">Opéra Garnier</text>
        <circle cx="242" cy="160" r="5" fill="#D94E41" stroke="#fff" stroke-width="1.5"/><text x="152" y="177">Champs-Élysées</text>
        <circle cx="348" cy="186" r="6" fill="#D94E41" stroke="#fff" stroke-width="2"/><text x="359" y="190">Louvre</text>
        <circle cx="486" cy="176" r="6" fill="#D94E41" stroke="#fff" stroke-width="2"/><text x="497" y="180">Centre Pompidou</text>
      </g>
      <!-- Landmark pins Rive Gauche -->
      <g pointer-events="none" font-family="Plus Jakarta Sans, sans-serif" font-size="11.5" font-weight="700" fill="#0B4739">
        <circle cx="136" cy="316" r="6.5" fill="#1D8A72" stroke="#fff" stroke-width="2"/><text x="86" y="338">Tour Eiffel</text>
        <circle cx="222" cy="296" r="6" fill="#1D8A72" stroke="#fff" stroke-width="2"/><text x="192" y="317">Invalides</text>
        <circle cx="312" cy="284" r="6" fill="#1D8A72" stroke="#fff" stroke-width="2"/><text x="275" y="305">Musée d'Orsay</text>
        <circle cx="448" cy="322" r="6" fill="#1D8A72" stroke="#fff" stroke-width="2"/><text x="459" y="326">Quartiere Latino / Sorbona</text>
        <circle cx="468" cy="356" r="6" fill="#1D8A72" stroke="#fff" stroke-width="2"/><text x="479" y="360">Panthéon</text>
        <circle cx="372" cy="356" r="6" fill="#1D8A72" stroke="#fff" stroke-width="2"/><text x="360" y="360" text-anchor="end">Jardin du Luxembourg</text>
      </g>
      <!-- Île de la Cité -->
      <path id="mz-cite" class="map-zone" onclick="selectZone('cite', event)" d="M 380 242 C 392 223, 444 221, 470 238 C 474 248, 466 258, 444 260 C 414 262, 386 254, 380 242 Z" fill="#8C6DE0" stroke="#FFFFFF" stroke-width="2.5"/>
      <text x="426" y="246" text-anchor="middle" fill="#FFFFFF" font-size="10.5" font-weight="800" font-family="Plus Jakarta Sans, sans-serif" pointer-events="none">Cité</text>
      <!-- Île Saint-Louis -->
      <path id="mz-stlouis" class="map-zone" onclick="selectZone('stlouis', event)" d="M 484 240 C 492 229, 536 229, 548 242 C 550 252, 540 261, 514 261 C 492 260, 480 251, 484 240 Z" fill="#E0A52B" stroke="#FFFFFF" stroke-width="2.5"/>
      <text x="516" y="249" text-anchor="middle" fill="#14233C" font-size="10" font-weight="800" font-family="Plus Jakarta Sans, sans-serif" pointer-events="none">St-Louis</text>
      <!-- Callout pointers for the 2 islands -->
      <line x1="426" y1="224" x2="426" y2="208" stroke="#6D4CC2" stroke-width="1.8" pointer-events="none"/>
      <text x="426" y="204" text-anchor="middle" fill="#4A2E94" font-size="11" font-weight="800" font-family="Plus Jakarta Sans, sans-serif" pointer-events="none">Île de la Cité</text>
      <line x1="534" y1="232" x2="594" y2="215" stroke="#C98A14" stroke-width="1.8" pointer-events="none"/>
      <text x="646" y="216" text-anchor="middle" fill="#8A5D07" font-size="11" font-weight="800" font-family="Plus Jakarta Sans, sans-serif" pointer-events="none">Île Saint-Louis</text>
      <!-- Flow indicator -->
      <rect x="26" y="395" width="132" height="28" rx="14" fill="#14233C"/>
      <text x="92" y="413" text-anchor="middle" fill="#FFFFFF" font-size="11.5" font-weight="800" font-family="Plus Jakarta Sans, sans-serif">← corrente (Ovest)</text>
      <!-- Compass -->
      <g transform="translate(684, 58)">
        <circle cx="0" cy="0" r="24" fill="#FFFFFF" stroke="#14233C" stroke-width="2"/>
        <polygon points="0,-18 -4.5,-2 4.5,-2" fill="#D94E41"/>
        <polygon points="0,18 -4.5,2 4.5,2" fill="#94A3B8"/>
        <text x="0" y="-26" text-anchor="middle" fill="#14233C" font-size="11" font-weight="800" font-family="Plus Jakarta Sans, sans-serif">N</text>
      </g>
    </svg>
  </div>
  <div class="panel map-info">
    <div>
      <div class="zone-selector">
        <button type="button" id="zb-droite" class="zsel-btn active" style="background:#D94E41;" onclick="selectZone('droite', event)"><span class="zdot" style="background:#fff;"></span>Rive Droite</button>
        <button type="button" id="zb-gauche" class="zsel-btn" onclick="selectZone('gauche', event)"><span class="zdot bg-gauche"></span>Rive Gauche</button>
        <button type="button" id="zb-cite" class="zsel-btn" onclick="selectZone('cite', event)"><span class="zdot bg-cite"></span>Île de la Cité</button>
        <button type="button" id="zb-stlouis" class="zsel-btn" onclick="selectZone('stlouis', event)"><span class="zdot bg-stlouis"></span>Île Saint-Louis</button>
      </div>
      <div id="map-info-tag" class="info-tag soft-droite">Nord della Senna</div>
      <h3 id="map-info-title" class="info-title">Rive Droite</h3>
      <p id="map-info-desc" class="info-desc">La riva più grande e vivace: grandi musei, boulevard storici, teatri, shopping e la collina degli artisti.</p>
      <ul id="map-info-list" class="info-list">
        <li><strong>Louvre</strong> e <strong>Jardin des Tuileries</strong></li>
        <li><strong>Centre Pompidou</strong> e <strong>Opéra Garnier</strong></li>
        <li><strong>Champs-Élysées</strong> e <strong>Arc de Triomphe</strong></li>
        <li><strong>Montmartre</strong> e <strong>Sacré-Cœur</strong></li>
      </ul>
    </div>
    <button type="button" id="map-info-go" class="info-go bg-droite" onclick="goSelectedZone(event)">Apri le card di Rive Droite →</button>
  </div>
</div>
<div class="s-foot">
  <span>Mappa schematica (non in scala) pensata per orientarsi a colpo d'occhio</span>
  <span>Clicca su una zona o sui 4 pulsanti in alto a destra</span>
</div>

---

<div class="s-head">
  <div>
    <div class="s-kicker soft-cite">🏝️ Isola storica · Il cuore di Parigi</div>
    <h2 class="s-title">Île de la Cité</h2>
    <p class="s-sub">Qui nacque Parigi oltre 2.000 anni fa: clicca sulle card per scoprire le curiosità!</p>
  </div>
  <div class="s-tools">
    <div class="mini-locator">
      <svg viewBox="0 0 88 38" width="76" height="32" aria-hidden="true">
        <path d="M2 24 C22 14, 62 14, 86 24" fill="none" stroke="#2B84C7" stroke-width="14" stroke-linecap="round"/>
        <ellipse cx="38" cy="19" rx="11" ry="4.5" fill="#6D4CC2" stroke="#14233C" stroke-width="1.5"/>
        <ellipse cx="56" cy="19" rx="7" ry="3.5" fill="#E6DFD3"/>
      </svg>
    </div>
    <button type="button" class="btn-back" onclick="goSlide(3, event)">← Mappa</button>
    <span class="page-num">4 / 12</span>
  </div>
</div>
<div class="cards-grid">
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #6D4CC2;">
        <div>
          <div class="fc-top"><span class="fc-icon">⛪</span><span class="fc-badge soft-cite">Storia &amp; Gotico</span></div>
          <h3 class="fc-title">Cathédrale Notre-Dame</h3>
          <p class="fc-teaser">Il capolavoro gotico del XIII secolo, riaperto al pubblico nel dicembre 2024.</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-cite">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">Davanti alla facciata c'è il <strong>Point Zéro</strong>: da quel dischetto di bronzo nel pavimento si misurano ufficialmente tutte le distanze stradali di Francia!</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #6D4CC2;">
        <div>
          <div class="fc-top"><span class="fc-icon">🌈</span><span class="fc-badge soft-cite">Arte &amp; Luce</span></div>
          <h3 class="fc-title">Sainte-Chapelle</h3>
          <p class="fc-teaser">Cappella reale nascosta dentro l'antico complesso del Palais de Justice.</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-cite">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">Ha <strong>15 vetrate alte 15 metri</strong> con oltre 1.100 scene colorate: nelle giornate di sole sembra di entrare dentro un gigantesco caleidoscopio!</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #6D4CC2;">
        <div>
          <div class="fc-top"><span class="fc-icon">🏰</span><span class="fc-badge soft-cite">Rivoluzione</span></div>
          <h3 class="fc-title">La Conciergerie</h3>
          <p class="fc-teaser">Antico palazzo dei re di Francia affacciato sul ramo nord della Senna.</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-cite">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">Durante la Rivoluzione francese diventò una temutissima prigione: qui trascorse i suoi ultimi giorni la regina <strong>Maria Antonietta</strong>.</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #6D4CC2;">
        <div>
          <div class="fc-top"><span class="fc-icon">🌉</span><span class="fc-badge soft-cite">Panorama</span></div>
          <h3 class="fc-title">Pont Neuf</h3>
          <p class="fc-teaser">Attraversa la punta occidentale dell'isola unendo direttamente le due rive.</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-cite">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">Anche se si chiama <em>"Ponte Nuovo"</em>, è in realtà <strong>il ponte più antico di Parigi</strong>: fu inaugurato nel 1607 da re Enrico IV!</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
</div>
<div class="zone-strip soft-cite">
  <span><strong>Posizione:</strong> l'isola più grande e più occidentale delle due isole centrali.</span>
  <span>Ideale per: storia medievale e gotica</span>
</div>

---

<div class="s-head">
  <div>
    <div class="s-kicker soft-stlouis">🏝️ Isola tranquilla · Un angolo d'altri tempi</div>
    <h2 class="s-title">Île Saint-Louis</h2>
    <p class="s-sub">Subito a Est dell'Île de la Cité: piccola, elegante e perfetta da girare a piedi.</p>
  </div>
  <div class="s-tools">
    <div class="mini-locator">
      <svg viewBox="0 0 88 38" width="76" height="32" aria-hidden="true">
        <path d="M2 24 C22 14, 62 14, 86 24" fill="none" stroke="#2B84C7" stroke-width="14" stroke-linecap="round"/>
        <ellipse cx="38" cy="19" rx="11" ry="4.5" fill="#E6DFD3"/>
        <ellipse cx="56" cy="19" rx="7" ry="3.5" fill="#C98A14" stroke="#14233C" stroke-width="1.5"/>
      </svg>
    </div>
    <button type="button" class="btn-back" onclick="goSlide(3, event)">← Mappa</button>
    <span class="page-num">5 / 12</span>
  </div>
</div>
<div class="cards-grid">
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #C98A14;">
        <div>
          <div class="fc-top"><span class="fc-icon">🏘️</span><span class="fc-badge soft-stlouis">Passeggiata</span></div>
          <h3 class="fc-title">Rue Saint-Louis-en-l'Île</h3>
          <p class="fc-teaser">La strada centrale che attraversa l'isola da un'estremità all'altra.</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-stlouis">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">È lunga circa <strong>700 metri</strong> e piena di piccole librerie, botteghe e pasticcerie: si percorre tutta in 10 minuti, lontani dal traffico dei grandi viali!</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #C98A14;">
        <div>
          <div class="fc-top"><span class="fc-icon">🍨</span><span class="fc-badge soft-stlouis">Relax &amp; Cibo</span></div>
          <h3 class="fc-title">Maison Berthillon</h3>
          <p class="fc-teaser">La gelateria artigianale più famosa di tutta Parigi.</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-stlouis">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">Aperto nel <strong>1954</strong>, prepara oltre 70 gusti di gelati e sorbetti (dalla fragola di bosco al cioccolato fondente): fare la fila qui è un vero rito parigino!</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #C98A14;">
        <div>
          <div class="fc-top"><span class="fc-icon">🎻</span><span class="fc-badge soft-stlouis">Panorama</span></div>
          <h3 class="fc-title">Pont Saint-Louis</h3>
          <p class="fc-teaser">Un corto ponte pedonale che collega direttamente le due isole sorelle.</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-stlouis">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">È amatissimo dai <strong>musicisti di strada</strong> e offre una delle prospettive fotografiche più belle sull'abside gotica di Notre-Dame.</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #C98A14;">
        <div>
          <div class="fc-top"><span class="fc-icon">🏛️</span><span class="fc-badge soft-stlouis">Architettura</span></div>
          <h3 class="fc-title">Hôtels particuliers</h3>
          <p class="fc-teaser">Eleganti palazzi nobiliari costruiti tutti nello stile del Seicento.</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-stlouis">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">Prima del '600 qui c'erano solo due isolotti usati come pascoli! Quando furono uniti, scrittori come <strong>Charles Baudelaire</strong> scelsero di abitarci.</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
</div>
<div class="zone-strip soft-stlouis">
  <span><strong>Posizione:</strong> l'isola più piccola e più orientale, collegata alla Cité da un ponte pedonale.</span>
  <span>Ideale per: pausa gelato e passeggiata silenziosa</span>
</div>

---

<div class="s-head">
  <div>
    <div class="s-kicker soft-droite">🔴 Nord della Senna · Parte 1 di 2</div>
    <h2 class="s-title">Rive Droite: arte e cuore elegante</h2>
    <p class="s-sub">I grandi musei, i giardini reali e i teatri storici sulla sponda nord.</p>
  </div>
  <div class="s-tools">
    <div class="mini-locator">
      <svg viewBox="0 0 88 38" width="76" height="32" aria-hidden="true">
        <path d="M2 2 L86 2 L86 22 Q44 10 2 22 Z" fill="#D94E41" opacity="0.88"/>
        <path d="M2 24 C22 14, 62 14, 86 24" fill="none" stroke="#2B84C7" stroke-width="8" stroke-linecap="round"/>
      </svg>
    </div>
    <button type="button" class="btn-back" onclick="goSlide(3, event)">← Mappa</button>
    <span class="page-num">6 / 12</span>
  </div>
</div>
<div class="cards-grid">
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #D94E41;">
        <div>
          <div class="fc-top"><span class="fc-icon">🔺</span><span class="fc-badge soft-droite">Arte &amp; Musei</span></div>
          <h3 class="fc-title">Musée du Louvre</h3>
          <p class="fc-teaser">Il museo più visitato al mondo, con la famosa piramide di vetro.</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-droite">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">Nato come fortezza e poi reggia, ospita la <strong>Gioconda</strong> e la <strong>Nike di Samotracia</strong>: dedicando 30 secondi a ogni opera servirebbero settimane per vederlo tutto!</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #D94E41;">
        <div>
          <div class="fc-top"><span class="fc-icon">🌳</span><span class="fc-badge soft-droite">Relax</span></div>
          <h3 class="fc-title">Jardin des Tuileries</h3>
          <p class="fc-teaser">Grande giardino storico che si apre subito a ovest del Louvre.</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-droite">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">È celebre per le <strong>sedie verdi mobili</strong>: puoi spostarle dove vuoi vicino alle fontane e rilassarti guardando le persone passare.</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #D94E41;">
        <div>
          <div class="fc-top"><span class="fc-icon">🎨</span><span class="fc-badge soft-droite">Arte Moderna</span></div>
          <h3 class="fc-title">Centre Pompidou</h3>
          <p class="fc-teaser">Iconico edificio colorato (in grande ristrutturazione dal 2025 al 2030).</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-droite">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">È costruito <strong>"al contrario"</strong>: tubi e impianti stanno tutti fuori! Ogni colore indica una funzione: blu aria, verde acqua, giallo elettricità, rosso scale e ascensori.</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #D94E41;">
        <div>
          <div class="fc-top"><span class="fc-icon">🎭</span><span class="fc-badge soft-droite">Storia &amp; Musica</span></div>
          <h3 class="fc-title">Opéra Garnier</h3>
          <p class="fc-teaser">Sontuoso teatro dell'Ottocento nel cuore dei grandi magazzini.</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-droite">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">Sotto il palco esiste un <strong>vero bacino d'acqua sotterraneo</strong> creato per stabilizzare l'edificio: è stato l'ispirazione per il romanzo <em>Il Fantasma dell'Opera</em>!</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
</div>
<div class="zone-strip soft-droite">
  <span><strong>Dove si trova:</strong> a Nord della Senna (sopra l'Île de la Cité e il centro).</span>
  <span>Prossima slide: Champs-Élysées, Arco e Montmartre →</span>
</div>

---

<div class="s-head">
  <div>
    <div class="s-kicker soft-droite">🔴 Nord della Senna · Parte 2 di 2</div>
    <h2 class="s-title">Rive Droite: simboli e panorami</h2>
    <p class="s-sub">Dai viali monumentali fino alla collina più alta e artistica della città.</p>
  </div>
  <div class="s-tools">
    <div class="mini-locator">
      <svg viewBox="0 0 88 38" width="76" height="32" aria-hidden="true">
        <path d="M2 2 L86 2 L86 22 Q44 10 2 22 Z" fill="#D94E41" opacity="0.88"/>
        <path d="M2 24 C22 14, 62 14, 86 24" fill="none" stroke="#2B84C7" stroke-width="8" stroke-linecap="round"/>
      </svg>
    </div>
    <button type="button" class="btn-back" onclick="goSlide(3, event)">← Mappa</button>
    <span class="page-num">7 / 12</span>
  </div>
</div>
<div class="cards-grid">
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #D94E41;">
        <div>
          <div class="fc-top"><span class="fc-icon">🛍️</span><span class="fc-badge soft-droite">Viale simbolo</span></div>
          <h3 class="fc-title">Champs-Élysées</h3>
          <p class="fc-teaser">Il viale più celebre di Parigi, tra negozi, cinema e grandi alberi.</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-droite">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">È lungo quasi <strong>2 km</strong>, collega Place de la Concorde all'Arc de Triomphe ed è tradizionalmente il traguardo finale del <strong>Tour de France</strong>!</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #D94E41;">
        <div>
          <div class="fc-top"><span class="fc-icon">🏛️</span><span class="fc-badge soft-droite">Storia &amp; Vista</span></div>
          <h3 class="fc-title">Arc de Triomphe</h3>
          <p class="fc-teaser">Maestoso arco alto 50 metri al centro di una rotonda da record.</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-droite">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">Da qui partono <strong>12 viali a forma di stella</strong>! Salendo i 284 gradini si vede una vista dritta perfetta fino alla Tour Eiffel e al Louvre.</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #D94E41;">
        <div>
          <div class="fc-top"><span class="fc-icon">🖌️</span><span class="fc-badge soft-droite">Arte &amp; Atmosfera</span></div>
          <h3 class="fc-title">Montmartre</h3>
          <p class="fc-teaser">Un quartiere a forma di villaggio arroccato su una collina a nord.</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-droite">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">A fine '800 ci vissero pittori come <strong>Picasso, Van Gogh e Renoir</strong>. Ancora oggi a <em>Place du Tertre</em> gli artisti disegnano ritratti all'aperto!</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #D94E41;">
        <div>
          <div class="fc-top"><span class="fc-icon">🕌</span><span class="fc-badge soft-droite">Panorama</span></div>
          <h3 class="fc-title">Sacré-Cœur</h3>
          <p class="fc-teaser">La grande basilica bianca che domina lo skyline di Parigi dall'alto.</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-droite">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">È rivestita in pietra di <strong>travertino</strong> che reagisce con l'acqua piovana rilasciando calcite bianca: in pratica <strong>si pulisce da sola</strong> con la pioggia!</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
</div>
<div class="zone-strip soft-droite">
  <span><strong>Orientamento:</strong> Montmartre sta molto a Nord; Champs-Élysées e Arco a Nord-Ovest.</span>
  <span>Ideale per: tramonti dall'alto e passeggiate</span>
</div>

---

<div class="s-head">
  <div>
    <div class="s-kicker soft-gauche">🟢 Sud della Senna · Parte 1 di 2</div>
    <h2 class="s-title">Rive Gauche: la Parigi da cartolina</h2>
    <p class="s-sub">La celebre torre in ferro, i prati dei picnic e i musei più amati sulla riva sud.</p>
  </div>
  <div class="s-tools">
    <div class="mini-locator">
      <svg viewBox="0 0 88 38" width="76" height="32" aria-hidden="true">
        <path d="M2 14 C22 24, 62 24, 86 14" fill="none" stroke="#2B84C7" stroke-width="8" stroke-linecap="round"/>
        <path d="M2 18 Q44 30 86 18 L86 36 L2 36 Z" fill="#1D8A72" opacity="0.88"/>
      </svg>
    </div>
    <button type="button" class="btn-back" onclick="goSlide(3, event)">← Mappa</button>
    <span class="page-num">8 / 12</span>
  </div>
</div>
<div class="cards-grid">
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #1D8A72;">
        <div>
          <div class="fc-top"><span class="fc-icon">🗼</span><span class="fc-badge soft-gauche">Panorama</span></div>
          <h3 class="fc-title">Tour Eiffel</h3>
          <p class="fc-teaser">Il simbolo assoluto della Francia, inaugurato per l'Expo del 1889.</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-gauche">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">È alta <strong>330 metri</strong> con le antenne! Doveva essere smontata dopo 20 anni, ma fu salvata perché era perfetta per gli esperimenti con la radio.</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #1D8A72;">
        <div>
          <div class="fc-top"><span class="fc-icon">🧺</span><span class="fc-badge soft-gauche">Relax &amp; Foto</span></div>
          <h3 class="fc-title">Champ-de-Mars</h3>
          <p class="fc-teaser">Il lunghissimo viale verde ai piedi della Tour Eiffel.</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-gauche">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">Si chiama "Campo di Marte" perché in origine era un terreno di <strong>addestramento militare</strong> dedicato al dio della guerra: oggi ospita picnic e concerti!</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #1D8A72;">
        <div>
          <div class="fc-top"><span class="fc-icon">🕰️</span><span class="fc-badge soft-gauche">Arte &amp; Musei</span></div>
          <h3 class="fc-title">Musée d'Orsay</h3>
          <p class="fc-teaser">La casa dei capolavori impressionisti (Monet, Renoir, Van Gogh).</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-gauche">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">Fino al 1939 era una <strong>grande stazione ferroviaria</strong>! I suoi due enormi orologi in vetro sono ancora uno dei punti panoramici più fotografati di Parigi.</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #1D8A72;">
        <div>
          <div class="fc-top"><span class="fc-icon">✨</span><span class="fc-badge soft-gauche">Storia</span></div>
          <h3 class="fc-title">Hôtel des Invalides</h3>
          <p class="fc-teaser">Grande complesso storico riconoscibile dalla cupola dorata brillante.</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-gauche">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">Nato per curare i soldati feriti, oggi ospita il Museo dell'Esercito e la monumentale <strong>tomba di Napoleone Bonaparte</strong> sotto la cupola d'oro!</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
</div>
<div class="zone-strip soft-gauche">
  <span><strong>Ricorda:</strong> la Tour Eiffel è sulla <strong>Rive Gauche</strong>, lato Ovest della città!</span>
  <span>Prossima slide: Quartiere Latino e Luxembourg →</span>
</div>

---

<div class="s-head">
  <div>
    <div class="s-kicker soft-gauche">🟢 Sud della Senna · Parte 2 di 2</div>
    <h2 class="s-title">Rive Gauche: cultura, studio e parchi</h2>
    <p class="s-sub">L'anima intellettuale e giovane di Parigi, proprio davanti alle due isole.</p>
  </div>
  <div class="s-tools">
    <div class="mini-locator">
      <svg viewBox="0 0 88 38" width="76" height="32" aria-hidden="true">
        <path d="M2 14 C22 24, 62 24, 86 14" fill="none" stroke="#2B84C7" stroke-width="8" stroke-linecap="round"/>
        <path d="M2 18 Q44 30 86 18 L86 36 L2 36 Z" fill="#1D8A72" opacity="0.88"/>
      </svg>
    </div>
    <button type="button" class="btn-back" onclick="goSlide(3, event)">← Mappa</button>
    <span class="page-num">9 / 12</span>
  </div>
</div>
<div class="cards-grid">
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #1D8A72;">
        <div>
          <div class="fc-top"><span class="fc-icon">📚</span><span class="fc-badge soft-gauche">Cultura &amp; Giovani</span></div>
          <h3 class="fc-title">Quartiere Latino</h3>
          <p class="fc-teaser">Stradine vivaci piene di librerie, caffè, crêperie e scuole storiche.</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-gauche">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">Non c'entra l'America Latina! Si chiama così perché nel <strong>Medioevo</strong> studenti e professori universitari parlavano quotidianamente in <strong>latino</strong>.</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #1D8A72;">
        <div>
          <div class="fc-top"><span class="fc-icon">🎓</span><span class="fc-badge soft-gauche">Università</span></div>
          <h3 class="fc-title">La Sorbona</h3>
          <p class="fc-teaser">Una delle università più famose e antiche di tutta Europa.</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-gauche">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">Fu fondata nel <strong>1257</strong> da Robert de Sorbon! Da oltre 750 anni attira studenti, scienziati e filosofi da ogni parte del mondo.</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #1D8A72;">
        <div>
          <div class="fc-top"><span class="fc-icon">⚖️</span><span class="fc-badge soft-gauche">Storia &amp; Scienza</span></div>
          <h3 class="fc-title">Le Panthéon</h3>
          <p class="fc-teaser">Maestoso tempio neoclassico sulla collina di Sainte-Geneviève.</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-gauche">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">Ospita le tombe di <strong>Marie Curie, Victor Hugo e Voltaire</strong>. Al centro pende il celebre <strong>pendolo di Foucault</strong>, che dimostra la rotazione della Terra!</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
  <div class="flip-card" onclick="toggleFlip(this, event)">
    <div class="flip-inner">
      <div class="flip-face flip-front" style="border-top:5px solid #1D8A72;">
        <div>
          <div class="fc-top"><span class="fc-icon">⛵</span><span class="fc-badge soft-gauche">Relax</span></div>
          <h3 class="fc-title">Jardin du Luxembourg</h3>
          <p class="fc-teaser">Uno dei parchi più belli e curati di Parigi, con il Palazzo del Senato.</p>
        </div>
        <span class="fc-cta">Clicca per la curiosità ↻</span>
      </div>
      <div class="flip-face flip-back bg-gauche">
        <span class="fc-back-title">Lo sapevi?</span>
        <p class="fc-back-text">Si estende per <strong>23 ettari</strong>: nella grande vasca ottagonale, da oltre un secolo i bambini spingono piccole <strong>barchette a vela di legno</strong> con un bastoncino!</p>
        <span class="fc-back-hint">Clicca per tornare ↺</span>
      </div>
    </div>
  </div>
</div>
<div class="zone-strip soft-gauche">
  <span><strong>Dove si trova:</strong> proprio di fronte all'Île de la Cité, basta attraversare un ponte!</span>
  <span>Ideale per: storia della scienza, libri e relax</span>
</div>

---

<div class="s-head">
  <div>
    <div class="s-kicker" style="background:#EFEADF;color:#14233C;">🐌 Curiosità extra</div>
    <h2 class="s-title">La "chiocciola" degli arrondissement</h2>
    <p class="s-sub">I 20 municipi di Parigi girano a spirale come il guscio di una lumaca (<em>escargot</em>) partendo dal centro.</p>
  </div>
  <div class="s-tools">
    <button type="button" class="btn-back" onclick="goSlide(3, event)">← Mappa</button>
    <span class="page-num">10 / 12</span>
  </div>
</div>
<div class="arr-layout">
  <div class="panel" style="display:flex;align-items:center;justify-content:center;background:#FBF9F4;">
    <svg viewBox="0 0 460 360" width="100%" height="340" aria-label="Spirale semplificata dei 20 arrondissement di Parigi">
      <path d="M 228 175 C 228 150, 260 148, 270 172 C 282 204, 240 228, 200 218 C 148 206, 134 148, 168 106 C 216 52, 316 66, 344 134 C 378 214, 326 298, 232 308 C 128 320, 48 250, 48 162" fill="none" stroke="#D9CEBA" stroke-width="10" stroke-linecap="round"/>
      <path d="M 228 175 C 228 150, 260 148, 270 172 C 282 204, 240 228, 200 218 C 148 206, 134 148, 168 106 C 216 52, 316 66, 344 134 C 378 214, 326 298, 232 308 C 128 320, 48 250, 48 162" fill="none" stroke="#14233C" stroke-width="2" stroke-dasharray="6 8" opacity="0.45"/>
      <!-- River stripe across spiral -->
      <path d="M 20 225 C 120 185, 210 198, 290 212 C 350 222, 395 255, 440 285" fill="none" stroke="#2B84C7" stroke-width="22" opacity="0.28" stroke-linecap="round"/>
      <text x="58" y="340" fill="#1D8A72" font-size="12" font-weight="800" font-family="Plus Jakarta Sans, sans-serif">SUD · Rive Gauche (5°, 6°, 7°...)</text>
      <text x="315" y="34" fill="#D94E41" font-size="12" font-weight="800" font-family="Plus Jakarta Sans, sans-serif">NORD · Rive Droite (1°, 8°, 9°, 18°...)</text>
      <!-- Key interactive nodes -->
      <g class="arr-node" onclick="selectArr('1', event)"><circle id="an-1" cx="222" cy="172" r="21" fill="#D94E41" stroke="#14233C" stroke-width="3"/><text x="222" y="177" text-anchor="middle" fill="#fff" font-size="13" font-weight="800" font-family="Plus Jakarta Sans, sans-serif">1°</text></g>
      <g class="arr-node" onclick="selectArr('4', event)"><circle id="an-4" cx="268" cy="196" r="19" fill="#6D4CC2" stroke="#fff" stroke-width="2.5"/><text x="268" y="201" text-anchor="middle" fill="#fff" font-size="12.5" font-weight="800" font-family="Plus Jakarta Sans, sans-serif">4°</text></g>
      <g class="arr-node" onclick="selectArr('5', event)"><circle id="an-5" cx="242" cy="242" r="19" fill="#1D8A72" stroke="#fff" stroke-width="2.5"/><text x="242" y="247" text-anchor="middle" fill="#fff" font-size="12.5" font-weight="800" font-family="Plus Jakarta Sans, sans-serif">5°</text></g>
      <g class="arr-node" onclick="selectArr('6', event)"><circle id="an-6" cx="192" cy="236" r="19" fill="#1D8A72" stroke="#fff" stroke-width="2.5"/><text x="192" y="241" text-anchor="middle" fill="#fff" font-size="12.5" font-weight="800" font-family="Plus Jakarta Sans, sans-serif">6°</text></g>
      <g class="arr-node" onclick="selectArr('7', event)"><circle id="an-7" cx="136" cy="212" r="19" fill="#1D8A72" stroke="#fff" stroke-width="2.5"/><text x="136" y="217" text-anchor="middle" fill="#fff" font-size="12.5" font-weight="800" font-family="Plus Jakarta Sans, sans-serif">7°</text></g>
      <g class="arr-node" onclick="selectArr('8', event)"><circle id="an-8" cx="144" cy="134" r="19" fill="#D94E41" stroke="#fff" stroke-width="2.5"/><text x="144" y="139" text-anchor="middle" fill="#fff" font-size="12.5" font-weight="800" font-family="Plus Jakarta Sans, sans-serif">8°</text></g>
      <g class="arr-node" onclick="selectArr('9', event)"><circle id="an-9" cx="212" cy="108" r="19" fill="#D94E41" stroke="#fff" stroke-width="2.5"/><text x="212" y="113" text-anchor="middle" fill="#fff" font-size="12.5" font-weight="800" font-family="Plus Jakarta Sans, sans-serif">9°</text></g>
      <g class="arr-node" onclick="selectArr('18', event)"><circle id="an-18" cx="268" cy="68" r="21" fill="#D94E41" stroke="#fff" stroke-width="2.5"/><text x="268" y="73" text-anchor="middle" fill="#fff" font-size="12.5" font-weight="800" font-family="Plus Jakarta Sans, sans-serif">18°</text></g>
    </svg>
  </div>
  <div class="arr-detail">
    <p style="font-size:14px;font-weight:700;color:#5A6577;text-transform:uppercase;letter-spacing:0.06em;">Clicca un numero per esplorare</p>
    <div class="arr-btns">
      <button type="button" id="ab-1" class="arr-btn active" onclick="selectArr('1', event)">1°</button>
      <button type="button" id="ab-4" class="arr-btn" onclick="selectArr('4', event)">4°</button>
      <button type="button" id="ab-5" class="arr-btn" onclick="selectArr('5', event)">5°</button>
      <button type="button" id="ab-6" class="arr-btn" onclick="selectArr('6', event)">6°</button>
      <button type="button" id="ab-7" class="arr-btn" onclick="selectArr('7', event)">7°</button>
      <button type="button" id="ab-8" class="arr-btn" onclick="selectArr('8', event)">8°</button>
      <button type="button" id="ab-9" class="arr-btn" onclick="selectArr('9', event)">9°</button>
      <button type="button" id="ab-18" class="arr-btn" onclick="selectArr('18', event)">18°</button>
    </div>
    <div id="arr-badge" class="info-tag soft-droite" style="align-self:flex-start;">Rive Droite + punta Cité</div>
    <h3 id="arr-title" style="font-family:'Fraunces',Georgia,serif;font-size:32px;color:#14233C;">1er arrondissement</h3>
    <p id="arr-text" style="font-size:17px;color:#334155;line-height:1.48;">È il punto di partenza della spirale! Comprende il <strong>Louvre</strong>, i <strong>Jardin des Tuileries</strong> e la punta ovest dell'Île de la Cité (Sainte-Chapelle, Conciergerie e Pont Neuf).</p>
    <div class="memory-box" style="margin-top:auto;">
      <strong>📬 Trucco sul CAP di Parigi:</strong><br>
      Gli ultimi due numeri del codice postale indicano l'arrondissement! Es.: <strong>75007</strong> = 7° (Tour Eiffel), <strong>75018</strong> = 18° (Montmartre).
    </div>
  </div>
</div>
<div class="s-foot">
  <span>Dal 1° al 20° arrondissement in senso orario</span>
  <span>Nota: le due isole sono divise tra il 1° e il 4°</span>
</div>

---

<div class="s-head">
  <div>
    <div class="s-kicker" style="background:#EFEADF;color:#14233C;">🔎 Mappa mentale interattiva</div>
    <h2 class="s-title">Riepilogo: esplora per interesse</h2>
    <p class="s-sub">Scegli un tema e scopri subito in quale zona si trovano i luoghi giusti.</p>
  </div>
  <div class="s-tools">
    <button type="button" class="btn-back" onclick="goSlide(3, event)">← Mappa</button>
    <button type="button" class="btn-back" onclick="goSlide(12, event)">Quiz →</button>
    <span class="page-num">11 / 12</span>
  </div>
</div>
<div class="filter-bar">
  <div class="filter-pills">
    <button type="button" class="f-btn active" data-filter="all" onclick="filterPlaces('all', event)">✨ Tutti</button>
    <button type="button" class="f-btn" data-filter="arte" onclick="filterPlaces('arte', event)">🎨 Arte &amp; Musei</button>
    <button type="button" class="f-btn" data-filter="storia" onclick="filterPlaces('storia', event)">📜 Storia</button>
    <button type="button" class="f-btn" data-filter="panorama" onclick="filterPlaces('panorama', event)">📸 Panorami</button>
    <button type="button" class="f-btn" data-filter="relax" onclick="filterPlaces('relax', event)">🌿 Relax &amp; Cibo</button>
  </div>
  <div id="f-count" class="f-count">16 luoghi visualizzati</div>
</div>
<div class="exp-grid">
  <div class="exp-col" style="border-top:6px solid #D94E41;">
    <div class="exp-col-head c-droite">Rive Droite</div>
    <div class="exp-col-sub">Nord della Senna</div>
    <div class="exp-item" data-tags="arte storia" data-color="#D94E41"><strong>Musée du Louvre</strong><span>Arte · Storia</span></div>
    <div class="exp-item" data-tags="arte" data-color="#D94E41"><strong>Centre Pompidou</strong><span>Arte moderna</span></div>
    <div class="exp-item" data-tags="storia arte" data-color="#D94E41"><strong>Opéra Garnier</strong><span>Storia · Musica</span></div>
    <div class="exp-item" data-tags="relax panorama" data-color="#D94E41"><strong>Champs-Élysées &amp; Arco</strong><span>Viale · Panorama</span></div>
    <div class="exp-item" data-tags="arte panorama relax" data-color="#D94E41"><strong>Montmartre &amp; Sacré-Cœur</strong><span>Arte · Panorama</span></div>
  </div>
  <div class="exp-col" style="border-top:6px solid #1D8A72;">
    <div class="exp-col-head c-gauche">Rive Gauche</div>
    <div class="exp-col-sub">Sud della Senna</div>
    <div class="exp-item" data-tags="panorama storia" data-color="#1D8A72"><strong>Tour Eiffel &amp; Champ-de-Mars</strong><span>Panorama · Storia</span></div>
    <div class="exp-item" data-tags="arte panorama" data-color="#1D8A72"><strong>Musée d'Orsay</strong><span>Arte · Panorama</span></div>
    <div class="exp-item" data-tags="storia" data-color="#1D8A72"><strong>Invalides</strong><span>Storia · Napoleone</span></div>
    <div class="exp-item" data-tags="storia relax" data-color="#1D8A72"><strong>Quartiere Latino &amp; Sorbona</strong><span>Storia · Relax</span></div>
    <div class="exp-item" data-tags="storia relax" data-color="#1D8A72"><strong>Panthéon &amp; Luxembourg</strong><span>Storia · Parco</span></div>
  </div>
  <div class="exp-col" style="border-top:6px solid #6D4CC2;">
    <div class="exp-col-head c-cite">Île de la Cité</div>
    <div class="exp-col-sub">Cuore storico</div>
    <div class="exp-item" data-tags="storia arte" data-color="#6D4CC2"><strong>Notre-Dame</strong><span>Storia · Gotico</span></div>
    <div class="exp-item" data-tags="arte storia" data-color="#6D4CC2"><strong>Sainte-Chapelle</strong><span>Arte · Vetrate</span></div>
    <div class="exp-item" data-tags="storia" data-color="#6D4CC2"><strong>Conciergerie</strong><span>Storia · Rivoluzione</span></div>
    <div class="exp-item" data-tags="panorama storia" data-color="#6D4CC2"><strong>Pont Neuf</strong><span>Panorama · Ponte antico</span></div>
  </div>
  <div class="exp-col" style="border-top:6px solid #C98A14;">
    <div class="exp-col-head c-stlouis">Île Saint-Louis</div>
    <div class="exp-col-sub">Isola tranquilla</div>
    <div class="exp-item" data-tags="relax" data-color="#C98A14"><strong>Maison Berthillon</strong><span>Relax · Gelato</span></div>
    <div class="exp-item" data-tags="relax panorama" data-color="#C98A14"><strong>Pont &amp; Rue Saint-Louis</strong><span>Relax · Panorama</span></div>
  </div>
</div>
<div class="s-foot">
  <span>Ottimo per creare un itinerario personalizzato su una sola riva</span>
  <span>Pronto per la sfida? Clicca su Quiz →</span>
</div>

---

<div class="s-head">
  <div>
    <div class="s-kicker" style="background:#FFF3CF;color:#8A5D07;">🏆 Sfida finale</div>
    <h2 class="s-title">Quiz: di che parte della Senna si tratta?</h2>
    <p class="s-sub">10 domande lampo per mettere alla prova il tuo orientamento parigino.</p>
  </div>
  <div class="s-tools">
    <button type="button" class="btn-back" onclick="goSlide(3, event)">← Mappa</button>
    <span class="page-num">12 / 12</span>
  </div>
</div>
<div class="quiz-box" id="quiz-active">
  <div class="quiz-top">
    <div class="quiz-progress-wrap"><div id="quiz-bar" class="quiz-progress-bar"></div></div>
    <div id="quiz-score" class="quiz-score">Punti: 0 / 0</div>
  </div>
  <div class="quiz-question">
    <div id="quiz-qnum" class="quiz-qnum">Domanda 1 di 10</div>
    <div id="quiz-monument" class="quiz-monument">Tour Eiffel</div>
    <div id="quiz-clue" class="quiz-clue">La celebre torre di ferro alta 330 metri con le antenne.</div>
  </div>
  <div class="quiz-options">
    <button type="button" class="q-opt" data-zone="droite" onclick="answerQuiz('droite', event)"><span class="zdot bg-droite" style="width:14px;height:14px;"></span>Rive Droite</button>
    <button type="button" class="q-opt" data-zone="gauche" onclick="answerQuiz('gauche', event)"><span class="zdot bg-gauche" style="width:14px;height:14px;"></span>Rive Gauche</button>
    <button type="button" class="q-opt" data-zone="cite" onclick="answerQuiz('cite', event)"><span class="zdot bg-cite" style="width:14px;height:14px;"></span>Île de la Cité</button>
    <button type="button" class="q-opt" data-zone="stlouis" onclick="answerQuiz('stlouis', event)"><span class="zdot bg-stlouis" style="width:14px;height:14px;"></span>Île Saint-Louis</button>
  </div>
  <div id="quiz-feedback" class="quiz-feedback">
    <span id="quiz-fb-text">Scegli una delle 4 zone per rispondere!</span>
    <button type="button" id="quiz-next" class="btn-next" disabled onclick="nextQuiz(event)">Prossima domanda →</button>
  </div>
</div>
<div class="quiz-box" id="quiz-end" style="display:none;">
  <div class="quiz-end">
    <div style="font-size:64px;">🎉</div>
    <div style="font-size:15px;font-weight:800;letter-spacing:0.08em;text-transform:uppercase;color:#5A6577;">Risultato finale</div>
    <div id="quiz-final-score" class="quiz-end-score">8 / 10</div>
    <div id="quiz-final-msg" style="font-size:22px;color:#334155;max-width:650px;">Ottimo orientamento! Sei pronto per guidare la classe tra i ponti di Parigi.</div>
    <div style="display:flex;gap:14px;margin-top:14px;">
      <button type="button" class="btn-primary" onclick="restartQuiz(event)">🔄 Rigioca il quiz</button>
      <button type="button" class="btn-back" style="padding:14px 22px;font-size:17px;" onclick="goSlide(3, event)">Torna alla mappa</button>
    </div>
  </div>
</div>
<div class="s-foot">
  <span>Suggerimento: in classe si può votare per alzata di mano prima di cliccare!</span>
  <span>Fine presentazione · Parigi</span>
</div>

<script>
(function() {
  var currentSelectedZone = 'droite';
  var ZONE_DATA = {
    droite: {
      name: 'Rive Droite',
      tag: 'Nord della Senna',
      tagClass: 'info-tag soft-droite',
      color: '#D94E41',
      slide: 6,
      desc: 'La riva più ampia e vivace: ospita i grandi musei, i boulevard dello shopping, i teatri storici e la collina artistica.',
      items: [
        '<strong>Louvre</strong> e <strong>Jardin des Tuileries</strong>',
        '<strong>Centre Pompidou</strong> e <strong>Opéra Garnier</strong>',
        '<strong>Champs-Élysées</strong> e <strong>Arc de Triomphe</strong>',
        '<strong>Montmartre</strong> e <strong>Sacré-Cœur</strong>'
      ]
    },
    gauche: {
      name: 'Rive Gauche',
      tag: 'Sud della Senna',
      tagClass: 'info-tag soft-gauche',
      color: '#1D8A72',
      slide: 8,
      desc: 'Famosa per la Tour Eiffel, le università, le librerie e i grandi parchi: l\'anima culturale e studentesca di Parigi.',
      items: [
        '<strong>Tour Eiffel</strong> e <strong>Champ-de-Mars</strong>',
        '<strong>Musée d\'Orsay</strong> e <strong>Invalides</strong>',
        '<strong>Quartiere Latino</strong> e <strong>Sorbona</strong>',
        '<strong>Panthéon</strong> e <strong>Jardin du Luxembourg</strong>'
      ]
    },
    cite: {
      name: 'Île de la Cité',
      tag: 'Isola centrale (ovest)',
      tagClass: 'info-tag soft-cite',
      color: '#6D4CC2',
      slide: 4,
      desc: 'Il nucleo antico dove è nata Parigi oltre 2.000 anni fa: qui si concentrano cattedrali e palazzi medievali.',
      items: [
        '<strong>Cathédrale Notre-Dame</strong> e <em>Point Zéro</em>',
        '<strong>Sainte-Chapelle</strong> (vetrate gotiche)',
        '<strong>La Conciergerie</strong> (prigione reale)',
        '<strong>Pont Neuf</strong> (il ponte più antico)'
      ]
    },
    stlouis: {
      name: 'Île Saint-Louis',
      tag: 'Isola centrale (est)',
      tagClass: 'info-tag soft-stlouis',
      color: '#C98A14',
      slide: 5,
      desc: 'La "sorella minore" dell\'Île de la Cité: elegante, silenziosa e piena di palazzi del Seicento e botteghe.',
      items: [
        '<strong>Rue Saint-Louis-en-l\'Île</strong> (700 m)',
        '<strong>Maison Berthillon</strong> (gelato famoso)',
        '<strong>Pont Saint-Louis</strong> (ponte pedonale)',
        '<strong>Hôtels particuliers</strong> del Seicento'
      ]
    }
  };
  var ARR_DATA = {
    '1': { badge: 'Rive Droite + punta Cité', cls: 'info-tag soft-droite', title: '1er arrondissement', text: 'È il punto di partenza della spirale! Comprende il <strong>Louvre</strong>, i <strong>Jardin des Tuileries</strong> e la punta ovest dell\'Île de la Cité (Sainte-Chapelle, Conciergerie e Pont Neuf).' },
    '4': { badge: 'Isole + Rive Droite', cls: 'info-tag soft-cite', title: '4e arrondissement', text: 'Include la parte est dell\'Île de la Cité (<strong>Notre-Dame</strong>), tutta l\'<strong>Île Saint-Louis</strong> e il <strong>Centre Pompidou</strong> (con lo storico quartiere del Marais).' },
    '5': { badge: 'Rive Gauche', cls: 'info-tag soft-gauche', title: '5e arrondissement', text: 'È il cuore del <strong>Quartiere Latino</strong>: qui si trovano la <strong>Sorbona</strong> e il <strong>Panthéon</strong>, nella parte più antica della riva sud.' },
    '6': { badge: 'Rive Gauche', cls: 'info-tag soft-gauche', title: '6e arrondissement', text: 'Famoso per i caffè letterari, le librerie storiche e soprattutto per il grande <strong>Jardin du Luxembourg</strong> con la vasca delle barchette.' },
    '7': { badge: 'Rive Gauche', cls: 'info-tag soft-gauche', title: '7e arrondissement', text: 'Uno degli indirizzi più iconici al mondo: ospita la <strong>Tour Eiffel</strong>, lo <strong>Champ-de-Mars</strong>, gli <strong>Invalides</strong> e il <strong>Musée d\'Orsay</strong>.' },
    '8': { badge: 'Rive Droite', cls: 'info-tag soft-droite', title: '8e arrondissement', text: 'La Parigi dei grandi viali: comprende gli <strong>Champs-Élysées</strong> e l\'<strong>Arc de Triomphe</strong> (che incrocia anche il 16° e il 17°).' },
    '9': { badge: 'Rive Droite', cls: 'info-tag soft-droite', title: '9e arrondissement', text: 'Celebre per lo spettacolo e lo shopping: qui sorge l\'<strong>Opéra Garnier</strong>, vicino ai grandi magazzini storici.' },
    '18': { badge: 'Rive Droite (Nord)', cls: 'info-tag soft-droite', title: '18e arrondissement', text: 'Saliamo a nord sulla collina di <strong>Montmartre</strong> fino alla basilica bianca del <strong>Sacré-Cœur</strong>: una delle viste migliori su tutta la città!' }
  };
  var QUIZ_QUESTIONS = [
    { m: 'Tour Eiffel', clue: 'La celebre torre in ferro alta 330 metri con le antenne.', a: 'gauche', exp: 'La Tour Eiffel e lo Champ-de-Mars si trovano a sud della Senna, sulla Rive Gauche (7° arr.).' },
    { m: 'Cathédrale Notre-Dame', clue: 'Il capolavoro gotico accanto al "Point Zéro".', a: 'cite', exp: 'Notre-Dame sorge al centro del cuore storico di Parigi, sull\'Île de la Cité.' },
    { m: 'Musée du Louvre', clue: 'La piramide di vetro e la Gioconda.', a: 'droite', exp: 'Il Louvre si affaccia sul lato nord della Senna, quindi è sulla Rive Droite (1° arr.).' },
    { m: 'Maison Berthillon', clue: 'La gelateria artigianale più famosa di Parigi.', a: 'stlouis', exp: 'Berthillon si trova lungo la via principale della piccola e tranquilla Île Saint-Louis!' },
    { m: 'Montmartre & Sacré-Cœur', clue: 'Il quartiere degli artisti con la basilica bianca sulla collina.', a: 'droite', exp: 'Montmartre è molto a nord della Senna, sulla Rive Droite (18° arr.).' },
    { m: 'Panthéon & Sorbona', clue: 'Il tempio dei "Grandi Uomini" e la celebre università.', a: 'gauche', exp: 'Siamo nel Quartiere Latino, a sud della Senna: Rive Gauche (5° arr.).' },
    { m: 'Pont Neuf', clue: 'Si chiama "Nuovo" ma è il ponte più antico della città (1607).', a: 'cite', exp: 'Il Pont Neuf attraversa proprio la punta occidentale dell\'Île de la Cité.' },
    { m: 'Opéra Garnier', clue: 'Teatro dell\'Ottocento con un bacino d\'acqua sotterraneo.', a: 'droite', exp: 'L\'Opéra Garnier si trova a nord del Louvre, sulla Rive Droite (9° arr.).' },
    { m: 'Musée d\'Orsay', clue: 'Un\'antica stazione ferroviaria piena di quadri impressionisti.', a: 'gauche', exp: 'Il Musée d\'Orsay si trova proprio di fronte al Louvre, ma sul lato sud: Rive Gauche!' },
    { m: 'Rue Saint-Louis-en-l\'Île', clue: 'La via lunga 700 metri con botteghe e palazzi del Seicento.', a: 'stlouis', exp: 'È la strada principale che taglia da parte a parte l\'Île Saint-Louis.' }
  ];
  var qIdx = 0;
  var qScore = 0;
  var qAnswered = 0;
  var qLocked = false;
  window.goSlide = function(n, ev) {
    if (ev && ev.stopPropagation) ev.stopPropagation();
    var targetHash = '#' + n;
    if (window.location.hash !== targetHash) {
      window.location.hash = targetHash;
    }
    var el = document.getElementById(String(n));
    if (el && el.scrollIntoView) {
      el.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }
  };
  window.setRiverView = function(dir, ev) {
    if (ev && ev.stopPropagation) ev.stopPropagation();
    var exp = document.getElementById('river-explorer');
    var status = document.getElementById('river-status-box');
    var bw = document.getElementById('btn-face-west');
    var be = document.getElementById('btn-face-east');
    var topT = document.getElementById('label-top-text');
    var botT = document.getElementById('label-bot-text');
    var hd = document.getElementById('hand-droite-text');
    var hg = document.getElementById('hand-gauche-text');
    if (dir === 'west') {
      exp.setAttribute('transform', 'translate(340, 170) rotate(0)');
      bw.className = 'toggle-btn active';
      be.className = 'toggle-btn';
      status.className = 'river-status ok';
      status.innerHTML = '<strong>✅ Regola ufficiale!</strong><br>Dai le spalle alla sorgente e guarda dove scorre l\'acqua (verso <strong>Ovest</strong>). Ora la destra è il <strong>Nord</strong> e la sinistra è il <strong>Sud</strong>.';
      topT.textContent = 'MANO DESTRA';
      botT.textContent = 'MANO SINISTRA';
      hd.textContent = '→ Destra';
      hg.textContent = '← Sinistra';
    } else {
      exp.setAttribute('transform', 'translate(340, 170) rotate(180)');
      bw.className = 'toggle-btn';
      be.className = 'toggle-btn warn-active';
      status.className = 'river-status warn';
      status.innerHTML = '<strong>⚠️ Attenzione, non vale!</strong><br>Se guardi verso la sorgente (<strong>Est</strong>), ti sembra invertito: le rive però non cambiano mai nome, perché si guarda <em>sempre</em> la corrente!';
      topT.textContent = 'Sembra sinistra!';
      botT.textContent = 'Sembra destra!';
      hd.textContent = '← Resta Nord!';
      hg.textContent = '→ Resta Sud!';
    }
  };
  window.selectZone = function(key, ev) {
    if (ev && ev.stopPropagation) ev.stopPropagation();
    currentSelectedZone = key;
    var d = ZONE_DATA[key];
    ['droite','gauche','cite','stlouis'].forEach(function(k) {
      var shape = document.getElementById('mz-' + k);
      var btn = document.getElementById('zb-' + k);
      if (shape) {
        if (k === key) shape.classList.add('selected');
        else shape.classList.remove('selected');
      }
      if (btn) {
        if (k === key) {
          btn.classList.add('active');
          btn.style.background = ZONE_DATA[k].color;
          btn.innerHTML = '<span class="zdot" style="background:#fff;"></span>' + ZONE_DATA[k].name;
        } else {
          btn.classList.remove('active');
          btn.style.background = '#FFFFFF';
          btn.innerHTML = '<span class="zdot" style="background:' + ZONE_DATA[k].color + ';"></span>' + ZONE_DATA[k].name;
        }
      }
    });
    var tag = document.getElementById('map-info-tag');
    tag.className = d.tagClass;
    tag.textContent = d.tag;
    document.getElementById('map-info-title').textContent = d.name;
    document.getElementById('map-info-desc').textContent = d.desc;
    document.getElementById('map-info-list').innerHTML = d.items.map(function(i) { return '<li>' + i + '</li>'; }).join('');
    var go = document.getElementById('map-info-go');
    go.style.background = d.color;
    go.textContent = 'Apri le card di ' + d.name + ' →';
  };
  window.goSelectedZone = function(ev) {
    if (ev && ev.stopPropagation) ev.stopPropagation();
    window.goSlide(ZONE_DATA[currentSelectedZone].slide, ev);
  };
  window.toggleFlip = function(card, ev) {
    if (ev && ev.stopPropagation) ev.stopPropagation();
    card.classList.toggle('flipped');
  };
  window.selectArr = function(num, ev) {
    if (ev && ev.stopPropagation) ev.stopPropagation();
    var info = ARR_DATA[num];
    Object.keys(ARR_DATA).forEach(function(k) {
      var b = document.getElementById('ab-' + k);
      var c = document.getElementById('an-' + k);
      if (b) b.className = (k === num) ? 'arr-btn active' : 'arr-btn';
      if (c) {
        c.setAttribute('stroke', (k === num) ? '#14233C' : '#FFFFFF');
        c.setAttribute('stroke-width', (k === num) ? '3.5' : '2.5');
      }
    });
    var badge = document.getElementById('arr-badge');
    badge.className = info.cls;
    badge.textContent = info.badge;
    document.getElementById('arr-title').textContent = info.title;
    document.getElementById('arr-text').innerHTML = info.text;
  };
  window.filterPlaces = function(tag, ev) {
    if (ev && ev.stopPropagation) ev.stopPropagation();
    document.querySelectorAll('.f-btn').forEach(function(b) {
      b.classList.toggle('active', b.getAttribute('data-filter') === tag);
    });
    var count = 0;
    document.querySelectorAll('.exp-item').forEach(function(item) {
      var tags = (item.getAttribute('data-tags') || '').split(' ');
      var col = item.getAttribute('data-color') || '#14233C';
      if (tag === 'all') {
        item.classList.remove('dim', 'hit');
        item.style.borderColor = '#E6DFD3';
        count++;
      } else if (tags.indexOf(tag) !== -1) {
        item.classList.remove('dim');
        item.classList.add('hit');
        item.style.borderColor = col;
        count++;
      } else {
        item.classList.remove('hit');
        item.classList.add('dim');
        item.style.borderColor = '#E6DFD3';
      }
    });
    document.getElementById('f-count').textContent = count + (count === 1 ? ' luogo evidenziato' : ' luoghi evidenziati');
  };
  function renderQuiz() {
    var activeBox = document.getElementById('quiz-active');
    var endBox = document.getElementById('quiz-end');
    if (qIdx >= QUIZ_QUESTIONS.length) {
      activeBox.style.display = 'none';
      endBox.style.display = 'flex';
      document.getElementById('quiz-final-score').textContent = qScore + ' / ' + QUIZ_QUESTIONS.length;
      var msg = 'Buon inizio! Ripassa la mappa e riprova: andrà alla grande.';
      if (qScore === 10) msg = 'Perfetto 10 su 10! Sei ufficialmente una guida esperta di Parigi!';
      else if (qScore >= 8) msg = 'Ottimo orientamento! Sai muoverti alla grande tra le due rive e le due isole.';
      else if (qScore >= 5) msg = 'Bel lavoro! Prova a ripassare la differenza tra le due isole e riparti.';
      document.getElementById('quiz-final-msg').textContent = msg;
      return;
    }
    activeBox.style.display = 'flex';
    endBox.style.display = 'none';
    qLocked = false;
    var item = QUIZ_QUESTIONS[qIdx];
    document.getElementById('quiz-qnum').textContent = 'Domanda ' + (qIdx + 1) + ' di ' + QUIZ_QUESTIONS.length;
    document.getElementById('quiz-monument').textContent = item.m;
    document.getElementById('quiz-clue').textContent = item.clue;
    document.getElementById('quiz-bar').style.width = (((qIdx + 1) / QUIZ_QUESTIONS.length) * 100) + '%';
    document.getElementById('quiz-score').textContent = 'Punti: ' + qScore + ' / ' + qAnswered;
    document.querySelectorAll('.q-opt').forEach(function(btn) {
      btn.classList.remove('correct', 'wrong');
      btn.disabled = false;
    });
    var fb = document.getElementById('quiz-feedback');
    fb.className = 'quiz-feedback';
    document.getElementById('quiz-fb-text').textContent = 'Scegli una delle 4 zone per rispondere!';
    var nx = document.getElementById('quiz-next');
    nx.disabled = true;
    nx.textContent = (qIdx === QUIZ_QUESTIONS.length - 1) ? 'Vedi risultato →' : 'Prossima domanda →';
  }
  window.answerQuiz = function(choice, ev) {
    if (ev && ev.stopPropagation) ev.stopPropagation();
    if (qLocked) return;
    qLocked = true;
    qAnswered++;
    var item = QUIZ_QUESTIONS[qIdx];
    var isOk = (choice === item.a);
    if (isOk) qScore++;
    document.querySelectorAll('.q-opt').forEach(function(btn) {
      var z = btn.getAttribute('data-zone');
      btn.disabled = true;
      if (z === item.a) btn.classList.add('correct');
      else if (z === choice && !isOk) btn.classList.add('wrong');
    });
    var fb = document.getElementById('quiz-feedback');
    fb.className = isOk ? 'quiz-feedback ok' : 'quiz-feedback bad';
    document.getElementById('quiz-fb-text').innerHTML = (isOk ? '<strong>✅ Esatto!</strong> ' : '<strong>❌ Quasi!</strong> ') + item.exp;
    document.getElementById('quiz-score').textContent = 'Punti: ' + qScore + ' / ' + qAnswered;
    document.getElementById('quiz-next').disabled = false;
  };
  window.nextQuiz = function(ev) {
    if (ev && ev.stopPropagation) ev.stopPropagation();
    qIdx++;
    renderQuiz();
  };
  window.restartQuiz = function(ev) {
    if (ev && ev.stopPropagation) ev.stopPropagation();
    qIdx = 0; qScore = 0; qAnswered = 0;
    renderQuiz();
  };
  renderQuiz();
})();
</script>
