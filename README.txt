AI Resume SaaS - Ready to Deploy

=== WHAT THIS DOES ===
A simple AI-powered resume and cover letter generator SaaS. Users can enter a job description and (optionally) their resume. The system generates a professional summary and cover letter preview for free, and you can charge for the full PDF download using a Stripe Payment Link.

=== HOW TO DEPLOY FREE ===
1️⃣ Go to https://vercel.com/signup (sign up free with Google).
2️⃣ Click "Add New Project" -> "Manual Deploy" -> drag this entire ZIP folder.
3️⃣ Add these environment variables (in Vercel dashboard -> Settings -> Environment Variables):
   - HUGGINGFACE_API_KEY = your free Hugging Face API key (optional)
   - OPENAI_API_KEY = your OpenAI key (optional)
   - NEXT_PUBLIC_STRIPE_PAYMENT_LINK = your Stripe payment link (optional)
4️⃣ Click "Deploy". Done!

=== HOW TO EARN MONEY ===
• Show free preview to users.
• For full PDF resume + cover letter, add a Stripe Payment Link ($3–$5).
• Promote your site on Reddit, LinkedIn, and TikTok.

=== FILES ===
This zip includes:
- Next.js + Tailwind frontend
- API route for Hugging Face / OpenAI
- PDF generator (server-side)
- Ready for Vercel deploy
