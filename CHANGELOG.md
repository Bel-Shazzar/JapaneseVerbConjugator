## 2026-12-27 (v1.0.2)
- return kanji of dekiru only if the input verb contains kanji
- use uv instead of poetry for dependency management
- update readme to reflect the changes in dependency management
- accept python 3.13, 3.14, 3.15 and 3.16
- accept iteration mark (u+3005) as valid character
- update github actions

## 2025-01-13 (v1.0.1)
- return kanji when conjugating "suru" in potential form (できる -> 出来る)

## 2025-01-13 (v1.0.0)
- use poetry for dependecies
- add support vor python <= 3.12
- remove support for python <= 3.7
- improve import possibilities
- add readme tests
- update black to 24.10

## 2022-07-14 (v0.4.0)
- add ta-, tari- and tara-forms
- add polite negative te-form with "masendeshita"

## 2022-07-10 (v0.3.2)
- add exceptions for [nasaru group](https://conjugator.reverso.net/conjugation-rules-model-japanese/model-%E3%81%AA%E3%81%95%E3%82%8B.html)

## 2022-07-09 (v0.3.1)
- fix import error

## 2022-07-09 (v0.3.0) - yanked
- add new method to generate by strings instead of Enums

## 2022-07-03 (v0.2.1)
- fix exceptions for verb iku

## 2022-07-02 (v0.2.0)
- fix missing te forms

## 2022-07-02 (v0.1.5)
- fix irregular causative polite and negative forms

## 2022-07-01 (v0.1.4)
- fix irregular passive polite and negative forms

## 2022-06-18 (v0.1.3)
- fix irregular volitional polite forms
- add exception for negative aru forms

## 2022-05-23 (v0.1.2)
- fix missing ri particle
- fix breaking import bug

## 2022-05-23 (v0.1.0) - broken
- added copula conjugator
- add error instead of returning None for irreg verbs
- use custom exceptions instead of `Exception`
- more refactoring

## 2022-05-20 (v0.0.1)
- configure setuptools
- use parametrized package for unittests
- rename packages in a more pythonic way
- update readme
- add support for `来る` in addition to `くる`
- allow kwargs in decorator
