# Privacy Policy for YouTube Comment Suggester

**Last updated:** February 16, 2026

## Overview

YouTube Comment Suggester is a Chrome extension that generates AI-powered comments for YouTube videos. This privacy policy explains what data we collect, how we use it, and your rights regarding that data.

## Data We Collect

### Account Information
- **Email address and password**: Collected when you create an account or log in. Used solely for authentication and identifying your account.

### YouTube Video Data
- **Video titles**: Extracted from the YouTube page you are viewing. Used to generate relevant comments.
- **Video transcripts**: Extracted from the YouTube page when using "Script-related" comment mode. Used to generate context-aware comments.

This video data is processed in real-time and is **not stored** on our servers after the comment is generated.

### Usage Data
- **Credit balance**: We track the number of credits remaining on your account to manage usage limits.

## How We Use Your Data

| Data | Purpose | Stored? |
|------|---------|---------|
| Email & password | Account authentication | Yes (securely via Supabase Auth) |
| Video title & transcript | Sent to Google Gemini API to generate comments | No (processed in real-time only) |
| Credit balance | Track remaining usage | Yes |

## Third-Party Services

We use the following third-party services:

- **Supabase** ([supabase.com](https://supabase.com)): Handles user authentication and credit tracking. See [Supabase Privacy Policy](https://supabase.com/privacy).
- **Google Gemini API** ([ai.google.dev](https://ai.google.dev)): Processes video titles and transcripts to generate comments. See [Google API Privacy Policy](https://policies.google.com/privacy).

## Data Storage

- Account credentials are managed by Supabase Auth with industry-standard encryption.
- Your credit balance is stored in our Supabase database and locally in Chrome's extension storage.
- User preferences (comment mode, response length) are stored locally in Chrome's extension storage and never transmitted to any server.

## Data We Do NOT Collect

- Browsing history
- Personal information beyond your email
- YouTube account credentials
- Video watch history
- Comments you post on YouTube

## Your Rights

You can at any time:

- **Delete your account**: Contact us to request account deletion and removal of all associated data.
- **Export your data**: Request a copy of all data we hold about you.
- **Stop data collection**: Uninstall the extension to immediately stop all data collection.

## Data Security

We implement appropriate security measures including:

- Encrypted data transmission (HTTPS) for all communications
- Secure authentication via Supabase Auth
- No storage of video content or generated comments on our servers

## Children's Privacy

This extension is not intended for use by children under 13. We do not knowingly collect data from children under 13.

## Changes to This Policy

We may update this privacy policy from time to time. Any changes will be reflected by updating the "Last updated" date at the top of this page.

## Contact

If you have questions about this privacy policy or your data, please contact:

**Email:** [thilinanamal@amplistorm.com] 

## Permissions Justification

This extension requires the following browser permissions:

- **activeTab**: To access the current YouTube tab and extract video information for comment generation.
- **scripting**: To inject scripts that read video titles, transcripts, and add reply suggestion buttons on YouTube pages.
- **storage**: To save your preferences and credit balance locally.
- **tabs**: To enable communication between the extension popup and YouTube pages.
