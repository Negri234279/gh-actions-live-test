# gh-actions-live-test

Throwaway **public** repo to exercise the homelab-display live GitHub Actions view.
Public = no Actions minute limits / queue. Every push runs `.github/workflows/ci.yml`
(build → package → deploy) with sleeps so the per-step progress is visible on the
wall display. Safe to delete anytime.
