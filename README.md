/* RESET */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* BODY */
body {
    font-family: "Segoe UI", Arial, sans-serif;
    background: radial-gradient(circle at top left, #e0f2fe, #f9fafb);
    color: #0f172a;
    transition: background 0.3s ease, color 0.3s ease;
}

/* DARK MODE */
body.dark-mode {
    background: radial-gradient(circle at top left, #020617, #020617);
    color: #e5e7eb;
}

/* HEADER */
.top-header {
    background: linear-gradient(120deg, #1d4ed8, #0f172a);
    color: #fff;
    padding: 16px 18px;
    box-shadow: 0 8px 24px rgba(15, 23, 42, 0.35);
}

.header-inner {
    max-width: 1000px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
}

.logo-area {
    display: flex;
    align-items: center;
    gap: 12px;
}

.logo-circle {
    width: 52px;
    height: 52px;
    background: rgba(59, 130, 246, 0.95);
    border-radius: 999px;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 22px;
    font-weight: 700;
    box-shadow: 0 10px 25px rgba(59, 130, 246, 0.6);
}

.logo-text h1 {
    font-size: 18px;
    font-weight: 600;
}

.logo-text p {
    font-size: 13px;
    opacity: 0.9;
}

/* THEME TOGGLE */
.theme-toggle {
    position: relative;
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 4px 12px;
    border-radius: 999px;
    border: 1px solid rgba(248, 250, 252, 0.4);
    background: rgba(15, 23, 42, 0.4);
    color: #f9fafb;
    cursor: pointer;
    font-size: 12px;
    transition: background 0.2s, transform 0.1s;
}

.theme-toggle:hover {
    background: rgba(15, 23, 42, 0.7);
    transform: translateY(-1px);
}

.toggle-circle {
    width: 20px;
    height: 20px;
    border-radius: 999px;
    background: #facc15;
    box-shadow: 0 0 12px rgba(250, 204, 21, 0.9);
}

/* MAIN LAYOUT */
main {
    padding: 24px 12px 32px;
}

.form-section {
    max-width: 1000px;
    margin: 0 auto;
    background: rgba(255, 255, 255, 0.9);
    border-radius: 24px;
    padding: 24px 20px 28px;
    box-shadow: 0 20px 45px rgba(15, 23, 42, 0.18);
    backdrop-filter: blur(10px);
    transition: background 0.3s ease, box-shadow 0.3s ease;
}

body.dark-mode .form-section {
    background: rgba(15, 23, 42, 0.9);
    box-shadow: 0 26px 60px rgba(0, 0, 0, 0.75);
}

.form-section h2 {
    font-size: 22px;
    margin-bottom: 4px;
}

.subtitle {
    font-size: 14px;
    color: #6b7280;
    margin-bottom: 18px;
}

body.dark-mode .subtitle {
    color: #9ca3af;
}

/* FIELDSETS */
fieldset {
    border-radius: 20px;
    border: 1px solid rgba(148, 163, 184, 0.5);
    padding: 16px 14px 14px;
    margin-bottom: 18px;
    background: rgba(248, 250, 252, 0.9);
    transition: background 0.3s, border-color 0.3s, box-shadow 0.2s;
}

body.dark-mode fieldset {
    background: rgba(15, 23, 42, 0.8);
    border-color: rgba(55, 65, 81, 0.9);
}

fieldset:hover {
    border-color: #2563eb;
    box-shadow: 0 12px 26px rgba(37, 99, 235, 0.15);
}

legend {
    padding: 0 8px;
    font-size: 13px;
    font-weight: 600;
    color: #1d4ed8;
}

body.dark-mode legend {
    color: #60a5fa;
}

/* SECTION TOGGLE (SHOW/HIDE) */
.section-toggle {
    font-size: 11px;
    margin-left: 8px;
    padding: 2px 8px;
    border-radius: 999px;
    border: 1px solid rgba(37, 99, 235, 0.5);
    cursor: pointer;
    color: #1d4ed8;
    background: rgba(219, 234, 254, 0.9);
    transition: background 0.2s, color 0.2s;
}

.section-toggle:hover {
    background: #1d4ed8;
    color: #eff6ff;
}

body.dark-mode .section-toggle {
    background: rgba(30, 64, 175, 0.8);
    color: #e5e7eb;
    border-color: rgba(129, 140, 248, 0.7);
}

/* FORM ROWS */
.form-row {
    display: flex;
    flex-direction: column;
    margin-bottom: 12px;
}

.card-row {
    background: rgba(255, 255, 255, 0.9);
    border-radius: 16px;
    padding: 10px 11px;
    box-shadow: 0 6px 16px rgba(15, 23, 42, 0.06);
    transition: transform 0.12s ease, box-shadow 0.12s ease, background 0.2s ease;
}

body.dark-mode .card-row {
    background: rgba(15, 23, 42, 0.95);
    box-shadow: 0 6px 18px rgba(0, 0, 0, 0.65);
}

.card-row:hover {
    transform: translateY(-1px);
    box-shadow: 0 10px 24px rgba(37, 99, 235, 0.15);
}

label {
    font-size: 13px;
    margin-bottom: 4px;
    font-weight: 500;
}

/* INPUTS */
input,
select,
textarea {
    border-radius: 999px;
    border: 1px solid #cbd5e1;
    padding: 9px 11px;
    font-size: 13px;
    outline: none;
    background: #f9fafb;
    transition: border-color 0.15s, box-shadow 0.15s, background 0.15s;
}

textarea {
    border-radius: 14px;
    resize: vertical;
    min-height: 120px;
}

body.dark-mode input,
body.dark-mode select,
body.dark-mode textarea {
    background: #020617;
    border-color: #334155;
    color: #e5e7eb;
}

input:focus,
select:focus,
textarea:focus {
    border-color: #2563eb;
    box-shadow: 0 0 0 1px rgba(37, 99, 235, 0.35);
    background: #ffffff;
}

body.dark-mode input:focus,
body.dark-mode select:focus,
body.dark-mode textarea:focus {
    background: #020617;
}

/* INLINE OPTIONS */
.inline-options {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    font-size: 13px;
}

/* PILL STYLE CHECKBOXES */
.pill-options {
    gap: 8px;
}

.pill-item {
    position: relative;
    display: inline-flex;
    align-items: center;
    padding: 4px 10px;
    border-radius: 999px;
    border: 1px solid #cbd5e1;
    cursor: pointer;
    user-select: none;
    transition: background 0.2s, border-color 0.2s, box-shadow 0.2s;
}

.pill-item input {
    display: none;
}

.pill-item span {
    font-size: 12px;
}

.pill-item:hover {
    border-color: #2563eb;
    box-shadow: 0 5px 14px rgba(37, 99, 235, 0.18);
}

/* When checkbox is checked */
.pill-item input:checked + span {
    background: #2563eb;
    color: #eff6ff;
    border-radius: 999px;
    padding: 3px 9px;
}

body.dark-mode .pill-item {
    border-color: #4b5563;
}

body.dark-mode .pill-item input:checked + span {
    background: #60a5fa;
    color: #020617;
}

/* TWO-COLUMN GRID */
.two-col {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
}

/* STATEMENT COLLAPSED STATE */
#statementSection.collapsed {
    padding-top: 0;
    padding-bottom: 0;
    margin-bottom: 0;
    max-height: 0;
    overflow: hidden;
    box-shadow: none;
    background: transparent;
}

/* BUTTONS */
.form-actions {
    display: flex;
    justify-content: flex-end;
    gap: 10px;
    margin-top: 6px;
}

button {
    cursor: pointer;
}

.btn-primary,
.btn-secondary {
    border-radius: 999px;
    padding: 9px 18px;
    font-size: 13px;
    border: none;
    font-weight: 500;
    transition: background 0.2s, transform 0.1s, box-shadow 0.2s;
}

.btn-primary {
    background: linear-gradient(120deg, #2563eb, #1d4ed8);
    color: #f9fafb;
    box-shadow: 0 10px 26px rgba(37, 99, 235, 0.45);
}

.btn-primary:hover {
    transform: translateY(-1px);
    box-shadow: 0 14px 34px rgba(37, 99, 235, 0.6);
}

.btn-secondary {
    background: #e5e7eb;
    color: #111827;
}

.btn-secondary:hover {
    background: #d1d5db;
    transform: translateY(-1px);
}

/* FOOTER */
.page-footer {
    text-align: center;
    font-size: 12px;
    color: #6b7280;
    padding-bottom: 20px;
}

body.dark-mode .page-footer {
    color: #9ca3af;
}

/* RESPONSIVE */
@media (max-width: 768px) {
    .header-inner {
        flex-direction: column;
        align-items: flex-start;
    }

    .two-col {
        grid-template-columns: 1fr;
    }

    .form-section {
        padding: 18px 14px 22px;
    }

    .form-actions {
        flex-direction: column-reverse;
        align-items: stretch;
    }

    .btn-primary,
    .btn-secondary {
        width: 100%;
        text-align: center;
    }
}
/* CENTER EVERYTHING */
.center-body {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
}

.center-all {
    display: flex;
    justify-content: center;
    align-items: center;
}

.center-all-text {
    text-align: center;
}

.form-section {
    text-align: center;
}