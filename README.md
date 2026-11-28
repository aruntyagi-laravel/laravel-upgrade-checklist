# Laravel Upgrade Checklist

A practical, step-by-step checklist for upgrading Laravel and PHP in production applications without drama. Use it for one major version at a time (e.g. 10 → 11 → 12 → 13).

Always check the official upgrade guide for each version: https://laravel.com/docs/upgrade and the support policy: https://laravel.com/docs/releases

---

## 0. Before you start

- [ ] Note current versions: `php -v`, `php artisan --version`
- [ ] Read the official upgrade guide for the **next** major version only
- [ ] List every Composer package and check it supports the target version (`composer outdated --direct`)
- [ ] Identify abandoned packages and plan replacements
- [ ] Agree a deploy window and a rollback plan

## 1. Safety net

- [ ] Fresh database backup **and** a tested restore
- [ ] Staging environment that mirrors production (same PHP, extensions, queue driver)
- [ ] A list of critical flows to test manually: login, registration, payments, emails, exports, scheduled jobs, webhooks
- [ ] Automated tests running in CI (even a few feature tests help)

## 2. PHP first

- [ ] Upgrade PHP on staging to a version supported by both the current and target Laravel
- [ ] Fix deprecation warnings in logs
- [ ] Check PHP extensions (intl, gd/imagick, redis, pdo drivers)

## 3. Framework and first-party packages

- [ ] Update `laravel/framework` constraint in `composer.json`
- [ ] Update first-party packages together (Sanctum, Horizon, Telescope, Cashier, Scout, Breeze/Jetstream, etc.)
- [ ] `composer update` and resolve conflicts one package at a time
- [ ] Apply the upgrade guide's "high impact" changes first, then medium and low

## 4. Third-party packages

- [ ] Update or replace packages that block the upgrade
- [ ] Re-publish config/migrations only where the package says so — diff before overwriting
- [ ] Check custom service providers and macros that touch framework internals

## 5. Application code

- [ ] Search for removed or renamed helpers and methods mentioned in the guide
- [ ] Review custom middleware, exception handler and auth guards
- [ ] Check queued job serialization and scheduled command definitions
- [ ] Clear and rebuild caches: `php artisan optimize:clear` then `config:cache`, `route:cache`, `view:cache`

## 6. Database

- [ ] New migrations only — never edit migrations that already ran in production
- [ ] Test migrations on a copy of production data
- [ ] Watch for default changes (e.g. column types, timestamps precision) noted in the guide

## 7. Front end

- [ ] Update Vite/Mix config and Node version if required
- [ ] Rebuild assets and check pages that use Livewire/Inertia/Vue/React

## 8. Test

- [ ] Run automated tests
- [ ] Walk through the critical-flow checklist on staging
- [ ] Run queue workers and the scheduler on staging for at least a day if possible

## 9. Deploy

- [ ] Maintenance mode (or zero-downtime deploy)
- [ ] Deploy code, `composer install --no-dev`, run migrations, rebuild caches
- [ ] `php artisan queue:restart` so workers load new code
- [ ] Monitor error tracking and logs closely for 24–48 hours

## 10. After

- [ ] Document the new versions and anything that changed
- [ ] Schedule the next upgrade before support ends

---

## Related

- [Laravel production checklist](https://github.com/aruntyagi-laravel/laravel-production-checklist)
- [Laravel SaaS launch checklist](https://github.com/aruntyagi-laravel/laravel-saas-launch-checklist)
- [Laravel 11 vs Laravel 12: what changed and how to upgrade](https://aruntyagi.com/blog/laravel-11-vs-laravel-12)
- [PHP security updates and version upgrades](https://aruntyagi.com/blog/php-security-updates-and-version-upgrades)

## Author

Maintained by **Arun Tyagi**, freelance Laravel developer in Noida, India — [aruntyagi.com](https://aruntyagi.com).
Need an upgrade done for you? See [Laravel maintenance & support](https://aruntyagi.com/maintenance-support).

## License

MIT
