# 🚀 ATS Resume Optimizer (Standalone Version)

**No API Keys Required! No Configuration! Just Deploy!**

Next.js 14 App Router application that analyzes and optimizes resumes for ATS compatibility using smart heuristics. No external AI dependencies - works 100% standalone.

---

## ✨ What You Get

- ✅ **PDF Upload & Analysis** - Drag-and-drop resume upload
- ✅ **ATS Compatibility Scoring** - 0-100 score across 7 categories
- ✅ **Smart Suggestions** - 8-15 actionable recommendations
- ✅ **3 Optimized Versions** - Generate PDFs for different ATS systems
- ✅ **Batch Export** - Download all as ZIP
- ✅ **Zero Configuration** - No API keys, no environment variables
- ✅ **FREE Forever** - No usage limits, no costs
- ✅ **Privacy First** - Session-based, no data stored

---

## 🎯 Instant Deploy to Vercel (2 Minutes)

### **Option 1: Web Interface (Easiest)**

1. Go to: **https://vercel.com/new**
2. Sign up (free with GitHub)
3. Click **"Import Project"**
4. Select your `ats-resume-optimizer` folder
5. Click **"Deploy"** (that's it - no configuration needed!)
6. Wait 2 minutes → Get your live URL! 🎉

### **Option 2: One-Command CLI**

```bash
cd ats-resume-optimizer
npm install -g vercel
vercel login
vercel --prod
```

---

## 💻 Local Development

```bash
npm install
npm run dev
```

Visit: http://localhost:3000

---

## 📦 What's Different in This Version?

This is a **standalone version** with AI functionality temporarily disabled:

**Removed:**
- ❌ Claude API dependency
- ❌ Gemini API dependency
- ❌ Environment variables
- ❌ API key configuration

**What Still Works:**
- ✅ PDF upload & parsing
- ✅ Smart heuristic analysis (rule-based)
- ✅ Scoring system (0-100)
- ✅ Actionable suggestions
- ✅ 3 optimized PDF versions
- ✅ All UI features
- ✅ ZIP batch download

**How It Works:**
- Uses intelligent heuristics to analyze resumes
- Checks for ATS best practices (formatting, sections, keywords)
- Generates optimized versions using smart templates
- No external API calls = instant results!

---

## 🎓 How the Analysis Works (Without AI)

The app analyzes your resume by checking:

1. **Section Structure** - Detects Contact, Summary, Experience, Education, Skills
2. **Format Compatibility** - Identifies tables, headers, graphics (ATS blockers)
3. **Contact Completeness** - Checks for email, phone, LinkedIn, location
4. **Action Verbs** - Scans for strong action verbs (managed, led, created, etc.)
5. **Quantifiable Achievements** - Looks for numbers, percentages, metrics
6. **Length** - Validates 1-2 page recommendation
7. **Keywords** - Basic keyword density analysis

**Result:** Accurate, instant analysis based on proven ATS best practices!

---

## 📊 Scoring Breakdown

- **Keyword optimization:** 25 points
- **Formatting & ATS compatibility:** 20 points
- **Content structure:** 15 points
- **Grammar & tone:** 15 points (base score)
- **Experience clarity:** 10 points
- **Skills presentation:** 10 points
- **Contact info:** 5 points

**Total:** 0-100 score

---

## 🔧 Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **PDF Input:** pdf-parse
- **PDF Output:** @react-pdf/renderer
- **File Processing:** JSZip
- **Upload:** react-dropzone
- **Deployment:** Vercel (serverless)
- **AI:** None (heuristic-based)

---

## 🎨 Features

### Upload Page
- Drag-and-drop PDF upload
- File validation (PDF only, max 10MB)
- Real-time feedback

### Analysis Page
- Visual score display (color-coded)
- Detailed category breakdown
- Categorized suggestions with checkboxes
- Live score preview

### Review Page
- Select optimization level (Conservative/Moderate/Aggressive)
- Choose 3 ATS targets (Generic, Workday, Greenhouse, Taleo, Lever, SuccessFactors)
- Clear descriptions

### Preview Page
- Side-by-side version comparison
- Individual PDF downloads
- Batch ZIP download
- Restart option

---

## 🆘 Troubleshooting

### Build Fails
```bash
rm -rf .next node_modules
npm install
npm run build
```

### PDF Extraction Fails
- Ensure PDF is text-based (not scanned)
- Try re-saving PDF from a different tool
- Check file size (max 10MB)

### Deployment Issues
- Verify all files are uploaded
- Check `package.json` exists in root
- View Vercel build logs for errors

---

## 🚀 Deployment Checklist

Before deploying:
- [ ] All files extracted from ZIP
- [ ] `package.json` in root directory
- [ ] No custom configuration needed
- [ ] Ready to import to Vercel!

After deploying:
- [ ] Visit your live URL
- [ ] Test PDF upload
- [ ] Verify scoring works
- [ ] Test PDF generation
- [ ] Download ZIP export

---

## 💡 Why This Version?

**Hassle-Free Deployment:**
- No API keys to configure
- No environment variables
- No external dependencies
- No monthly costs
- No rate limits
- No setup complexity

**Perfect For:**
- Quick deployment
- Testing and demos
- Personal use
- Small-scale projects
- Learning Next.js
- Budget-conscious users

---

## 🔄 Want AI Back Later?

This version uses smart heuristics, but if you want AI-powered analysis later:

1. Check `GEMINI_SETUP.md` for FREE Google Gemini integration
2. Or use the full AI version (requires API key)
3. Both versions available in separate packages

**Current Version:** Standalone (no AI)  
**Alternative:** AI-powered (requires Gemini/Claude API)

---

## 📄 License

MIT License - Free to use, modify, and distribute

---

## 🎉 You're Ready to Deploy!

No configuration needed. Just import to Vercel and go!

Questions? All documentation is in this folder.

**Deploy now:** https://vercel.com/new

---

**Version:** 2.0 (Standalone)  
**Last Updated:** October 2025  
**Stack:** Next.js 14 + TypeScript + Vercel
