# De Proosdij — website

Responsive editorial website for Restaurant De Proosdij in Meerssen.

## Files
- `index.html` — page structure, metadata and Restaurant structured data
- `styles.css` — responsive visual design
- `script.js` — accessible mobile navigation and header behavior
- `favicon.svg` — site icon

## Publishing

The `.github/workflows/deploy-siteground.yml` workflow publishes the site to the existing school webserver when files on `main` change.

Target webroot:
`$HOME/www/douwedeleuw.stellamariscollege.eu/public_html`

The workflow expects these GitHub Actions repository secrets:
- `SSH_HOST`
- `SSH_USER`
- `SSH_PORT`
- `SSH_PRIVATE_KEY`
- `SSH_PASSPHRASE` (only when the private key has a passphrase)

The workflow creates a backup of the existing site files before publishing. It does not configure DNS or hosting accounts.

## Business information

Restaurant De Proosdij, Markt 34, 6231 LS Meerssen  
Telephone: 043 201 21 27  
Email: info@deproosdijmeerssen.nl

Opening information and reservation links are based on the restaurant's official website.