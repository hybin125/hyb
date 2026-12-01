# Yanbin Hou's Academic Homepage

Website: https://hybin125.github.io/hyb/

Based on [Academic Pages](https://github.com/academicpages/academicpages.github.io), preserving its Jekyll layouts, responsive navigation, and light/dark themes. Template source commit: `c433dbd4f9f8295b9c010e33d764699220abf83b`. See [LICENSE](LICENSE).

## Content

- Site identity and contact email: `_config.yml`. The website is in English and does not display a portrait.
- Introduction: `_pages/about.md`.
- Education: `_data/education.yml`.
- Publications: `_publications/`. The FROD entry does not invent a DOI, PDF, or code link.
- Honors and certifications: `_data/honors.yml` and `_data/certificates.yml`.
- Navigation: `_data/navigation.yml`; custom styles: `_sass/_personal.scss`.

The public site includes an introduction, education, research publications, honors, and certifications. Internship experience, project experience, professional skills, the original job application resume, and the phone number are excluded.

## Deployment and Local Preview

Updates to `main` are built and deployed automatically through GitHub Actions. Keep `url: https://hybin125.github.io`, `baseurl: /hyb`, and the GitHub Actions publishing source in Pages settings.

For local preview, install Ruby, Bundler, and Node.js, then run:

```sh
bundle install
npm install
npm run build
bundle exec jekyll serve
```

Open http://localhost:4000/hyb/.
