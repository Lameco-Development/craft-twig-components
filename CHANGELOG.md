# Changelog

Release notes for versions before 1.4.1 are on [GitHub Releases](https://github.com/Lameco-Development/craft-twig-components/releases).

## [1.4.2](https://github.com/Lameco-Development/craft-twig-components/compare/1.4.1...1.4.2) (2026-12-24)


### Bug Fixes

* **deps:** Craft 5.12.8, Twig 3.32.1 en alle Composer-pakketten bij ([8798bd9](https://github.com/Lameco-Development/craft-twig-components/commit/8798bd906f31099bcd145e12d33b1e59de8eae0a))
* **deps:** Craft 5.12.8, Twig 3.32.1 en alle npm-pakketten bijwerken ([f8e8dc6](https://github.com/Lameco-Development/craft-twig-components/commit/f8e8dc6cd4ee64bd5fd9192f8321b701f964cb78))
* **deps:** Symfony 7.4.27 en Guzzle 7.19.1 in composer.lock ([5edcf96](https://github.com/Lameco-Development/craft-twig-components/commit/5edcf9648166dafbdfee564e5e5fa2a2eecc7424))
* **sprig:** geef activeClass in de paginering een standaardwaarde ([6b1819f](https://github.com/Lameco-Development/craft-twig-components/commit/6b1819f5198842e16010e28655c8e66875cd2575))

## 1.4.1 (2026-11-06)

### Bug Fixes

- The plugin no longer creates Twig while Craft is still loading plugins. It now configures each site Twig environment when Craft creates it, through `View::EVENT_AFTER_CREATE_TWIG`. Before this, every site request logged "Twig instantiated before Craft is fully initialized." (about 2,500 warnings a day on a busy site).
- `sprig/pagination` no longer triggers a deprecation on Twig 3.29 and later: the `activeClass` argument of its `numericLink` macro now has a default value. The HTML is unchanged.
