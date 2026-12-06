# 💻 Source Code Snippets — Electra (Electricity Bill Calculator)

**Project:** Electra — Electricity Consumption Tracker & Bill Calculator  
**Course:** Software Engineering (Project-Based Learning)  
**Full Source File:** `index.html`

---

## 1. Core Bill Calculation & Input Validation Logic (JavaScript)
This snippet validates user-entered meter readings (checking for blank fields, non-numeric text, negative values, and ensuring `Current Reading >= Previous Reading`) before calculating units consumed and estimated charges.

```javascript
function calculateBill(silent = false) {
    const prevRaw = document.getElementById('input-prev').value.trim();
    const currRaw = document.getElementById('input-curr').value.trim();
    const rateRaw = document.getElementById('input-rate').value.trim();

    // 1. Check for blank inputs
    if (prevRaw === '' || currRaw === '' || rateRaw === '') {
        if (!silent) playKeySound('error');
        showError('ERR: BLANK INPUT');
        return;
    }

    const prev = Number(prevRaw);
    const curr = Number(currRaw);
    const rate = Number(rateRaw);

    // 2. Numeric and non-negative validation
    if (!Number.isFinite(prev) || !Number.isFinite(curr) || !Number.isFinite(rate)) {
        if (!silent) playKeySound('error');
        showError('ERR: INVALID NUMBER');
        return;
    }
    if (prev < 0 || curr < 0 || rate < 0) {
        if (!silent) playKeySound('error');
        showError('ERR: NEGATIVE VALUE');
        return;
    }

    // 3. Ensure current meter reading is not less than previous reading
    if (curr < prev) {
        if (!silent) playKeySound('error');
        showError('ERR: CURRENT < PREV');
        return;
    }

    // 4. Core Calculation Formula
    const unitsConsumed = curr - prev;
    const estimatedBill = unitsConsumed * rate;

    if (!silent) playKeySound('equal');
    showOutput(unitsConsumed, estimatedBill, 'CALC • OK');
}
```

---

## 2. Smooth 60fps LCD Numeral Rolling Animation (`requestAnimationFrame`)
Animates the LCD screen numerals smoothly using a cubic ease-out curve whenever a new calculation is triggered.

```javascript
function showOutput(targetUnits, targetBill, statusText) {
    document.getElementById('lcd-status').textContent = statusText;
    document.getElementById('lcd-error-box').classList.add('hidden');
    document.getElementById('lcd-output-box').classList.remove('hidden');
    triggerLcdAnimation('lcd-pulse');

    if (countAnimationFrame) {
        cancelAnimationFrame(countAnimationFrame);
    }

    const startUnits = currentDisplayedUnits;
    const startBill = currentDisplayedBill;
    const duration = 360;
    const startTime = performance.now();

    const unitsEl = document.getElementById('out-units');
    const billEl = document.getElementById('out-bill');

    function step(now) {
        const elapsed = now - startTime;
        const progress = Math.min(elapsed / duration, 1);
        const ease = 1 - Math.pow(1 - progress, 3); // Cubic ease-out

        const valUnits = startUnits + (targetUnits - startUnits) * ease;
        const valBill = startBill + (targetBill - startBill) * ease;

        unitsEl.textContent = `${valUnits.toLocaleString('en-IN', {
            maximumFractionDigits: 2
        })} kWh`;

        billEl.textContent = `₹${valBill.toLocaleString('en-IN', {
            minimumFractionDigits: 2,
            maximumFractionDigits: 2
        })}`;

        if (progress < 1) {
            countAnimationFrame = requestAnimationFrame(step);
        } else {
            currentDisplayedUnits = targetUnits;
            currentDisplayedBill = targetBill;
        }
    }

    countAnimationFrame = requestAnimationFrame(step);
}
```

---

## 3. Synthesized Mechanical Key Audio Engine (Web Audio API)
Generates realistic key-switch clicks and calculation chimes directly in the browser without external audio assets.

```javascript
function playKeySound(type = 'digit') {
    if (!soundEnabled) return;
    const ctx = getAudioContext();
    if (!ctx) return;

    const now = ctx.currentTime;

    if (type === 'digit') {
        const jitter = 0.96 + Math.random() * 0.08;
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'triangle';
        osc.frequency.setValueAtTime(340 * jitter, now);
        osc.frequency.exponentialRampToValueAtTime(85, now + 0.032);
        gain.gain.setValueAtTime(0.14, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.035);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start(now);
        osc.stop(now + 0.036);
    } else if (type === 'equal') {
        [587.33, 880].forEach((freq, idx) => {
            const osc = ctx.createOscillator();
            const gain = ctx.createGain();
            const start = now + idx * 0.055;
            osc.type = 'sine';
            osc.frequency.setValueAtTime(freq, start);
            gain.gain.setValueAtTime(0.12, start);
            gain.gain.exponentialRampToValueAtTime(0.001, start + 0.22);
            osc.connect(gain);
            gain.connect(ctx.destination);
            osc.start(start);
            osc.stop(start + 0.23);
        });
    }
}
```

---

## 4. 3D Interactive Pointer Tilt & Floating Animations (CSS + JS)
Creates a continuous gentle levitation float and subtle 3D perspective tilt following desktop cursor movement.

```css
.float-wrapper {
    position: relative;
    z-index: 10;
    animation: gentleFloat 5.5s ease-in-out infinite;
    will-change: transform;
}

@keyframes gentleFloat {
    0%, 100% { transform: translateY(0px); }
    50% { transform: translateY(-10px); }
}

.lcd-screen {
    background: linear-gradient(180deg, #b8c9b0 0%, #c8d6c1 100%);
    box-shadow: inset 0 3px 10px rgba(15, 23, 42, 0.5);
}
```

```javascript
function initChassisTilt() {
    const chassis = document.getElementById('calc-chassis');
    if (!chassis || window.matchMedia('(pointer: coarse)').matches) return;

    document.addEventListener('mousemove', (e) => {
        const rect = chassis.getBoundingClientRect();
        const centerX = rect.left + rect.width / 2;
        const centerY = rect.top + rect.height / 2;
        const percentX = Math.max(-1, Math.min(1, (e.clientX - centerX) / (window.innerWidth / 2)));
        const percentY = Math.max(-1, Math.min(1, (e.clientY - centerY) / (window.innerHeight / 2)));

        chassis.style.transform = `rotateX(${(-percentY * 5.5).toFixed(2)}deg) rotateY(${(percentX * 5.5).toFixed(2)}deg)`;
    });
}
```