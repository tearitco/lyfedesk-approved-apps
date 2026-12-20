makehuman-targets 1: the MakeHuman body-shape data (base mesh and 1258 morph targets) in LyfeDesk's own split format, a data package for the MakeHuman C port in LyfeDesk (the `make_clone` book: sliders for gender, age, weight, muscle, height, proportions). Data only; installed by the LyfeDesk App Store into deps/makehuman-targets/, never inside an app package.

CONTENTS
  models/human_full_size.json   the MakeHuman base mesh (three.js JSON: 19158 vertices; material 0 = the body, the others are helper meshes)
  pdl/b00.pdl .. b12.pdl        the 1258 morph targets, 100 per bundle (bundle NN holds targets 100*NN .. 100*NN+99, in order; the App Store caps a package at 600 files, so no file per target). Each target: `TARGET | n | <original path> | 19158`, then `D | vertex | dx | dy | dz` rows, only the vertices the target moves; offsets are integer thousandths-of-a-unit (blend: v = base + 0.001 * sum(weight * d)). Read by `makehuman_dblend_op` (it also reads a single tNNNN.pdl per target)
  targets-index.txt             the 1258 original target paths in index order (file number n = line n + 1)
  target-list.json              the same list as published by the makehuman-data package
NOT INCLUDED: MakeHuman clothes, hair, eyes, skins and poses (community assets carry their own licences, to be checked one by one before they are published).

SOURCE AND TERMS
  Origin: makehuman.org, through the npm package `makehuman-data` 0.0.2 (author wassname), converted to this format by LyfeDesk (the C op `makehuman_split_op`).
  MakeHuman states that since September 2020 its core assets (base mesh, targets, proxies shipped with MakeHuman) are released under CC0 1.0 (https://static.makehumancommunity.org/about/license.html, https://static.makehumancommunity.org/oldsite/faq/what_changed_regarding_the_license_in_2020.html). The 2017 distribution this package was converted from was described as AGPL; its pages said targets derived from the base targets stay AGPL. If you redistribute, keep this notice and credit MakeHuman (http://www.makehumancommunity.org/) and its contributors (http://www.makehuman.org/halloffame.php); where the older AGPL wording applies to you, follow it. LyfeDesk's own conversion work (the split format and index) is offered under CC0.
  No warranty. The package carries no personal data.
