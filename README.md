# Shatrunjay Kumar Pandey — React Portfolio

Creative animated responsive portfolio built with React 18, TypeScript, Vite, Framer Motion and Lucide icons.

## Windows par run kaise karein
1. Node.js LTS install karein: https://nodejs.org/ (npm saath aata hai).
2. ZIP extract karein.
3. Extracted `shatrunjay-portfolio` folder kholein.
4. File Explorer ke address bar mein `cmd` type karke Enter dabayein.
5. Command Prompt mein chalayein:
   ```bash
   npm install
   npm run dev
   ```
6. Terminal mein dikhaya gaya URL kholein, aam taur par http://localhost:5173
7. Server band karne ke liye terminal mein Ctrl + C dabayein.

Agar PowerShell `npm.ps1` execution policy error de, Command Prompt use karein ya PowerShell mein `npm.cmd install` aur `npm.cmd run dev` chalayein.

## Production build
`npm run build` chalayein. Production files `dist` folder mein banengi.

## Publish karne se pehle
- `src/App.tsx` mein company names, job titles aur dates verify karein.
- Projects abhi labelled concepts hain, completed client work nahi. Inhe apne actual projects, screenshots aur live links se replace karein.
- Skills apni actual proficiency ke hisaab se update karein.

## GitHub + Vercel par free deployment
1. GitHub par `shatrunjay-portfolio` naam ka repository banayein.
2. ZIP file nahi, extracted folder ke andar ki files repository mein upload karein.
3. https://vercel.com/ par GitHub se sign in karein.
4. Add New → Project select karke repository import karein.
5. Vite defaults rehne dein aur Deploy click karein.
6. Vercel URL ko LinkedIn aur resume mein add karein.

Is project ko chalane ke liye API key ya paid service ki zaroorat nahi hai.
