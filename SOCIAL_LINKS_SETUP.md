# 🔗 Social Media Links Setup Guide

## Quick Update Instructions

Edit the exported `socialLinks` object in `config/social-links.ts`. The
`components/SocialLinks.tsx` component imports that object and uses its Discord
and Twitter URLs for the community cards.

## Link Format Examples

- **Discord**: `https://discord.gg/your-invite-code`
- **Twitter**: `https://twitter.com/yourhandle`
- **TikTok**: `https://www.tiktok.com/@yourhandle`
- **Instagram**: `https://www.instagram.com/yourhandle`
- **DubClub**: Your DubClub profile URL

After updating, commit and push - Vercel will auto-deploy
