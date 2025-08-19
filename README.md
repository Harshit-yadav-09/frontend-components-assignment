# Frontend Components Assignment

This project is part of my internship application.  
It contains two reusable React + TypeScript components, built with Storybook and tested using Vitest.

---

## ✨ Demo — Live Storybook Preview

👉 [View Storybook on Chromatic](https://68a4200e5e8f57205a3fc80c-nsdlyizjma.chromatic.com/)

---

## 📦 Features

- **InputField** — Customizable input component with label, placeholder, helper text, error states.
- **DataTable** — Sortable and selectable data table with configurable columns.
- Both components offer prop Controls in Storybook so you (or a reviewer) can interactively change values and see live updates.
- Responsive design, basic accessibility (ARIA), fully typed with TypeScript.

---

## 🚀 Getting Started

### Prerequisites

- Node.js >= 18
- pnpm (recommended) or npm/yarn

### Install dependencies

pnpm install


### Run Storybook (interactive demo and prop playground)

pnpm storybook


Open [http://localhost:6006](http://localhost:6006) in your browser.

---

## 📝 How to Use

- Launch Storybook (see above).
- Use the **Controls** panel in the Storybook UI to change props and see live results.
- All assignment features are showcased via Storybook stories.

---

## 🛠️ Tech Stack

- React + TypeScript
- Vite
- Storybook 9 (React/Vite builder)
- TailwindCSS for styling
- Vitest + @testing-library/react for testing

---

## 🏅 Assignment Coverage

- [x] Two components with typed props: InputField, DataTable
- [x] Demoable states (loading, error, empty, selectable, etc.)
- [x] Storybook docs and stories for all major states
- [x] Tests passing (run `pnpm test`)
- [x] Clean code structure, ready for recruiter review

---

## 📂 Repository Structure

src/
components/
input-field/
data-table/
stories/ # (default examples—can be deleted)
.storybook/ # Storybook config


---

## 👨‍💼 Author

Harshit Yadav  
[GitHub Profile](https://github.com/Harshit-yadav-09)

---

**Good luck reviewing! If you have any questions, feel free to reach out via GitHub.**
