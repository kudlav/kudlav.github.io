---
date: "2019-10-26"
title: KaM VUT
summary:
  S tvorbou mobilních aplikací jsem začal v roce 2019. Aplikace KaM VUT poskytuje nejdůležitější
  informace z oficiálních stránek Kolejí a Menz.
tags: ["Android", "Kotlin", "MVVM", "Live Data"]
cover:
  image: /myown/images/android_kam1.webp
---

Aplikace KaM VUT poskytuje ty nejdůležitější informace z oficiálních stránek Kolejí a Menz.
Zjištění nabídky i aktuálního kreditu nemůže být rychlejší.

Úvodní obrazovka ukazuje, která zařízení mají zveřejněnou nabídku, oblíbená se řadí na začátek.
U jídel nechybí cena, gramáž, složení a alergeny.
Po zadání čísla karty ISIC nebo VUT aplikace zobrazí také stav konta a historii transakcí.
K dispozici je v češtině, slovenštině a angličtině, s překladem lze pomoci na [Crowdin](https://crowdin.com/project/kam-vut).

S tvorbou mobilních aplikací jsem začal v roce 2019. Na aplikaci KaM VUT jsem si poprvé osahal Kotlin a specifika Androidu.
Nyní je postavena na architektuře _MVVM_ s _Live Data_ a _Coroutines_.

Veškerá data získává přímo z HTML stránek Kolejí a Menz.

![KaM VUT main screen](/myown/images/android_kam1.webp)
![KaM VUT menu](/myown/images/android_kam2.webp)
![KaM VUT account balance](/myown/images/android_kam3.webp)

- [Google Play](https://play.google.com/store/apps/details?id=com.kudlav.kam)
- [GitHub](https://github.com/kudlav/kam-vutbr)
