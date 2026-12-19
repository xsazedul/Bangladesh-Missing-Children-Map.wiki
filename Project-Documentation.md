Welcome to the Bangladesh-Missing-Children-Map wiki!
# Bangladesh Interactive Map & Missing Children Information Platform

## Overview

A map-first platform designed to support missing children reporting, location discovery, public awareness, and child safety across Bangladesh.

## Key Features

- Interactive Bangladesh map.
- Bilingual search in Bangla and English.
- Division, district, upazila, and union geographical data.
- Missing-child reporting system.
- Secure user authentication and OTP verification.
- Admin moderation and report management.
- Privacy-protected geographical information.
- Responsive desktop and mobile interface.

## Technology Stack

- Next.js
- TypeScript
- PostgreSQL 16
- PostGIS 3.7
- Tailwind CSS
- Playwright
- Node.js

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/bangladesh-missing-children-map.git
cd bangladesh-missing-children-map
```

Run the automated setup:

```bash
npm run setup
```

After successful installation, open:

- Public Platform: http://localhost:3000
- Admin Dashboard: http://localhost:3000/admin

## Database

The project uses PostgreSQL with PostGIS for geographical storage, spatial queries, and vector tile generation.

## Security & Privacy

Guardian contact details and exact residential coordinates are isolated from public report data. Public access is restricted to approved, privacy-safe information.

## Testing

```bash
npm run lint
npm run typecheck
npm test
npm run test:e2e
npm run build
```

## License

This project is intended to be distributed under the GNU Affero General Public License v3.0 (AGPL-3.0), subject to the repository's official LICENSE file.

## Disclaimer

This platform is intended to support missing-child awareness and reporting. It does not replace official law enforcement or emergency response services.

## Contribution

Contributions, bug reports, and suggestions are welcome. Please review the contribution guidelines before submitting changes.