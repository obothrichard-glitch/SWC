# Shiloh Word Church Website

Purple-and-gold responsive church website for Shiloh Word Church, Kampala, Uganda.

Based on the supplied *Shiloh Word Church — Mandate, Vision & Values* document.

## Included
- Public homepage, About, Ministries, Sermons, Events, Gallery and Prayer Request pages
- Supabase authentication foundation and role-based admin dashboard
- Database schema for pastor profiles, hero settings, livestreams/sermons, events, announcements, gallery, prayer requests and translations
- Supabase Storage bucket for hero images, pastor portraits, sermon thumbnails, event posters and gallery
- PWA manifest and icon; WhatsApp contact link
- Languages planned: English, Luganda, Swahili, French, Arabic and Spanish

## Setup
1. Install Node.js 20.9+.
2. Run `npm install`.
3. Copy `.env.example` to `.env.local` and add Supabase URL + anon/publishable key.
4. Run `supabase/migrations/001_initial_schema.sql` in Supabase SQL Editor.
5. Create first admin user in Supabase Auth, then add its profile:
   ```sql
   insert into public.profiles(id,full_name,role) values ('AUTH_USER_UUID','Church Super Admin','super_admin');
   ```
6. Run `npm run dev`.

## Security
Never commit Supabase service-role keys. Do not enable public administrator registration. Review RLS and test prayer request access before launch.

## Delivery scope
This repository is the first-stage application foundation. The public pages and database/auth foundation are included. The visual admin content manager includes forms for hero settings, pastor profiles and portraits, YouTube sermons/livestreams, events, gallery uploads, announcements and prayer inbox. Translation editing UI remains a follow-on milestone. The sample hero uses a demo image until replaced with church-approved media.
