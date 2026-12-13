---
author: "Kasra Madadipouya"
date: 2026-12-13T10:51:33+01:00
title: "LHS 1140 c atmosphere: JWST sees a hot, probably bare rock"
description: "Three JWST eclipse observations of the rocky super-Earth LHS 1140 c show a dayside close to the hottest a bare rock could be. That points to little or no atmosphere."
tags: ["exoplanets", "JWST", "LHS 1140", "super-Earth", "atmosphere"]
categories: ["Exoplanets", "News"]
cover:
  image: "/image/lhs-1140-c-atmosphere-jwst-bare-rock.jpg"
  alt: "LHS 1140 c atmosphere: JWST sees a hot, probably bare rock"
  caption: "credit: Rocky exoplanet TRAPPIST-1 b (illustration) (weic2309a) by NASA, ESA, CSA, J. Olmsted (STScI), T. P. Greene (NASA Ames), T. Bell (BAERI), E on Wikimedia Commons (CC BY 4.0)"
---

Well, here is a result that is a bit less exciting than a discovery, but still useful. A team led by Mark Fortune used the James Webb Space Telescope to look for the LHS 1140 c atmosphere, and the answer so far is that the planet looks like a hot bare rock. The paper, "Hot Rocks Survey III", is on [arXiv](https://arxiv.org/abs/2505.22186). It was first posted in 2025 and published in Astronomy & Astrophysics, and the arXiv page was updated again on 9 December 2026. So this is not brand new, but I think it is worth a look.

## How you test a rocky planet for air

LHS 1140 c is a rocky super-Earth orbiting a small red dwarf star. You can't photograph it directly, so the team watched the secondary eclipse: the moment the planet passes behind its star and its own glow disappears for a while. The dip in brightness tells you how much heat the planet gives off from its dayside.

That gives a brightness temperature, and the temperature is the clue. If the planet has an atmosphere, winds can carry heat around to the night side and the dayside stays cooler. If it is a dark bare rock with no air, the heat is simply radiated back out from the dayside, and it gets as hot as physics allows.

The team observed three eclipses with JWST's MIRI instrument and its F1500W filter, which looks at 15 micrometres. That wavelength is also very sensitive to carbon dioxide absorption, so a CO2 atmosphere would show up.

## What they found

The eclipse is detected at more than 5 sigma by both analysis methods and by an independent analysis. The measured dayside temperature is 561 ± 44 K. The maximum a bare, low-albedo rock could reach is 537 ± 9 K, so the measurement sits right next to the bare-rock limit.

From that, the authors exclude at more than 3 sigma a pure CO2 atmosphere with a surface pressure of 10 millibar or more, and a pure water atmosphere of 1 bar or more. Their conclusion is that the planet is consistent with a low-albedo bare rock with little or no atmosphere.

The paper also introduces a new way to handle correlated noise. Instead of summing the light into one curve, it fits the individual pixel light curves together with a shared eclipse model and a Gaussian process that tracks changes in the telescope's image shape. In simulations this down-weights pixels hit by systematics and gives more robust eclipse depths. I like that, because these signals are tiny and the noise is the real enemy.

## My take

An eclipse measurement alone can't prove an atmosphere is absent, and this is still a model-dependent result. The authors say it is consistent with a bare rock, not that it is proven. LHS 1140 c is also not in the habitable zone, so this is not a verdict on life. But it fits a pattern I keep seeing: small planets around red dwarfs struggle to hold on to air. The authors suggest the outer planet, LHS 1140 b, could help benchmark atmospheric escape around these stars, and that is the one I will be watching next.
