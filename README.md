# Email Signature — Sumi Lee

Source design: Figma "🚨PORTFOLIO" › Email Signature (node 2125:197)

## Files
- `signature.html` — the signature (table layout, inline styles, email-safe)
- `assets/logo.gif` — animated ring logo for email (142×60, shown at 71×30, ~45 KB, white background), made from the master below
- `01-Assets/SUMZ Ring Logo.gif` — full-size master animation (500×210, 302 KB, don't use in email)

## Clickable links
| Line | Link |
|---|---|
| Logo | https://sumzdesign.com |
| P | tel:+14375570107 |
| E | mailto:hello@sumzdesign.com |
| W | https://sumzdesign.com |
| in | https://www.linkedin.com/in/sumz/ |

## Install
1. The logo is hosted on GitHub Pages:
   `https://sumzdesign.github.io/email-signature/assets/logo.gif`
2. To update the logo, replace `assets/logo.gif`, then commit and push. The URL stays the same.
3. Open `signature.html` in Chrome → Select All (⌘A) → Copy (⌘C).
4. Paste into:
   - **Gmail:** Settings → See all settings → General → Signature
   - **Apple Mail:** Settings → Signatures (untick "Always match my default message font")
   - **Outlook:** Settings → Mail → Compose and reply → Email signature

## Notes
- Font: Helvetica Neue (Mac/iPhone), falling back to Helvetica, Arial (Windows) and the default sans-serif (Android).
- Outlook for Windows shows only the GIF's first frame, which is the full logo.
