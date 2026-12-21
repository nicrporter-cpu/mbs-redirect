# mbs-redirect

Sends every visit to munich-business-society.com (with or without www) to
https://isar-case-club.com, keeping the path, query and anchor:
`munich-business-society.com/team/` lands on `isar-case-club.com/team/`.

- One page per former page of the site: an instant meta refresh plus a
  canonical link, so it works without JavaScript and search engines move the
  old URLs to the new domain.
- `404.html` catches every other path; its script keeps the path.
- `partners.html` no longer exists and goes to `/for-companies/`.

GitHub Pages serves one custom domain per repository. The website repo
(mbs-website) uses isar-case-club.com, so the old domain is attached here.

## Switch day

1. Merge `icc-rebranding` into `main` in mbs-website; wait until
   https://isar-case-club.com loads, then turn on "Enforce HTTPS" there.
2. Here: add a `CNAME` file containing `munich-business-society.com`, push
   (or set the custom domain under Settings → Pages).
3. Once GitHub has issued the certificate, turn on "Enforce HTTPS" here too.

DNS stays as it is: the apex already points to the GitHub Pages IPs and
`www` is a CNAME to nicrporter-cpu.github.io. Don't touch the
`mail.munich-business-society.com` records, which Resend uses to send email.
