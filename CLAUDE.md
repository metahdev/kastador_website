# kastador.kz website: context for Claude

## The site
- Plain static HTML. No Next.js, no build step, no package.json in this folder.
  (The `package.json` one level up is only `pptxgenjs` for PowerPoint decks; unrelated.)
- `index.html` = 5 switchable design concepts (a–e) + a switcher. `glass.html` = a 6th concept.
  The visible switcher was removed on 2026-11-13 (commit 2360087). Concept **B "Decades"** is the default and the
  only one being developed, so it is the likely pick: confirm with the user. Others stay reachable via `#a-ru`…`#e-ru`.
  Languages: `#b-ru`, `#b-kk`, `#b-en` (header buttons; the choice is saved in localStorage key `kst2`).
- Images in `img/` (WebP, ~7.6 MB, relative paths). Language: Russian (`lang="ru"`); concepts include RU/KZ/EN text.
- Keep it static and AI-editable. If it ever needs shared layouts/many pages, use Astro (static output), not Next.js.

## To-do for go-live
1. Make the chosen design a single clean `index.html`: remove the switcher and other designs' HTML/CSS.
2. Add a contact form + `send.php` (PHP `mail()` via the hosting's own mail server, from a kastador.kz address).
   Add honeypot + simple rate limit. Data must stay on Kazakhstani servers: no Formspree/Google Forms.
   Ask the user which mailbox receives submissions and which fields the form needs.
3. Real `<title>`, meta description, favicon, Open Graph image (shared in WhatsApp/Telegram).
4. Self-host the fonts (currently loaded from Google Fonts) and keep only the ones the chosen design uses.
5. Don't deploy `.git`, `.DS_Store`, `CLAUDE.md`.
6. Deploy with a one-command `deploy.sh` (SFTP/FTP upload to `httpdocs`). Plesk "Git deploy" is also available on the plan.
   The repo has no confirmed GitHub remote.

## Hosting: idhost.kz (Kazakhtelecom), Plesk
- Plan: "KZ 1" Linux shared hosting (363 ₸/month; KZ 5 = 5 GB at 933 ₸ if space runs out). Paid to 2027-01-11.
- Plesk: https://plesk02.ismet.kz:8443 (Plesk Obsidian 18.0.82). System user `kastado1`.
  Easiest login: idhost.telecom.kz → Услуги → KZ 1 → One Click Login → Plesk.
  Never handle the password; the user logs in.
- Web root: `httpdocs`. Server public IP: `178.88.168.55`.
  The panel also shows `10.8.211.75`: that is internal, never use it.
- PHP available. Node.js, Git deploy, Laravel, WordPress, Joomla also offered.
  The exact PHP version has not been checked yet.
- SSL: Let's Encrypt is installed (covers kastador.kz + *.kastador.kz, auto-renews; valid to 2027-03-14).
- Mail: enabled in Plesk, DKIM selector `default`, webmail is Roundcube at webmail.kastador.kz.
  Mailboxes have been created by the user.
  Clients use `mail.kastador.kz`: IMAP 993 SSL, SMTP 587 STARTTLS, username = full address.

## DNS / domain
- Registrar: PS.kz (console.ps.kz). Domain paid to 2028-01-09.
- Nameservers: `ns2.hosting.ismet.kz` + `ns3.hosting.ismet.kz` (idhost). DNS records are edited in
  Plesk → Сайты и домены → kastador.kz → Хостинг и DNS → DNS, not at PS.kz.
  - A PS.kz DNS zone can't be created: "already owned by a different user".
  - ns3 returned SERVFAIL for kastador.kz; the user ticketed idhost (2026-12-14). Not critical.
- Records live on ns2: A @/mail/webmail → 178.88.168.55; www/ftp CNAME → kastador.kz;
  MX 10 mail02-hosting.ismet.kz; SPF `v=spf1 +a +mx +a:plesk02.ismet.kz -all`;
  DMARC `p=quarantine`; DKIM `default._domainkey`.

## Working with the user
- The user finds the idhost/PS.kz UIs confusing. Explain briefly, and stop and ask when unsure.
- Payments, plan upgrades and passwords: the user does these.
