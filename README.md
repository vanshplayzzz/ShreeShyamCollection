# Shree Shyam Collection

A mobile-first Next.js storefront starter for an Indian ethnic-wear shop.

## Included
- Ivory and maroon storefront
- Empty catalogue by default
- Product categories and search
- Shopping bag and wishlist
- COD checkout form
- Supabase product and order storage
- Basic administrator sign-in and order list

## Run locally
1. Install Node.js 20 or newer.
2. In this folder run `npm install`.
3. Copy `.env.example` to `.env.local`.
4. Create a Supabase project and add its URL and anon key to `.env.local`.
5. Run `supabase/schema.sql` in the Supabase SQL Editor.
6. Run `npm run dev` and open http://localhost:3000.

## Add your first products
Use the Supabase Table Editor and add rows to `products`. Set `is_active` to true. Upload product photos to Supabase Storage (or another image host) and paste each public image URL into `image_url`.

## Admin setup
Create an administrator user in Supabase Authentication. Copy that user's UUID and run the final INSERT statement in `supabase/schema.sql` with the real UUID. The `/admin` page then uses Supabase email/password authentication.

## Important launch checklist
- This starter stores COD orders. Online payment is intentionally not enabled; integrate Razorpay on a server-side route and verify payment signatures before accepting online orders.
- Add server-side validation, rate limiting, spam protection, order confirmation messages, and proper stock reservation before taking live orders.
- Configure Supabase Storage policies for product images.
- Review privacy, shipping, cancellation, returns, and exchange terms for your business.
- Never put a Supabase service-role key in browser code or commit `.env.local`.
- Use a parent/guardian's help for hosting, payment gateway, bank, and business registrations where required.
