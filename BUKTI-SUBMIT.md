# BUKTI-SUBMIT — Donut Duel

- Bounty: Donut Duel: Recipes Go Head-to-Head
- URL: https://make.fun/bounty/u-rainaaprilia-donut-duel-recipes-go-head-to-head-634fb6f7
- Slug: `u-rainaaprilia-donut-duel-recipes-go-head-to-head-634fb6f7`
- Repo tujuan: `donut-duel-recipes`
- Deadline: 13 Des 2026 08:00 WIB

## Entry (verbatim)

Burnt Honey & Toasted Milk Potato-Brioche Donuts
Yield: 8 fried brioche donuts (about 77 g dough each)

INGREDIENTS
Toasted Milk & Potato Base
- 100 g peeled floury potato (such as Russet or Yukon Gold), cut into 2 cm cubes (to yield 72 g riced mash)
- 35 g whole milk powder (30 g for dough, 5 g reserved for garnish)
Dough
- 260 g bread flour
- 105 g whole milk, warmed to 32–35°C
- 54 g egg yolks (3 large yolks, without shell)
- 35 g granulated sugar
- 5 g instant dry yeast
- 5 g fine sea salt
- 45 g unsalted butter, softened to 18–20°C
- 5 g pure vanilla extract
Frying
- 1,000 mL (approx. 920 g) neutral high-smoke-point oil (canola, sunflower, or peanut)
Burnt Honey & Crème Fraîche Glaze
- 35 g wildflower honey
- 35 g full-fat crème fraîche, room temperature
- 120 g icing sugar, sifted
- 1 g fine sea salt
- 5–10 g warm water, only if needed to adjust dipping consistency
- 2 g flaky sea salt (for finishing, alongside the 5 g reserved toasted milk powder)

METHOD
1. Boil the 100 g peeled potato in unsalted water for 12–15 minutes until fork-tender. Drain thoroughly, return to the warm pot for 1 minute to steam off surface moisture, press through a fine sieve or ricer, weigh exactly 72 g of mash, and cool to room temperature.
2. Toast the 35 g whole milk powder in a dry stainless-steel or light-colored skillet over low-medium heat for 3–4 minutes, stirring constantly with a heatproof spatula, until deeply golden and smelling like toasted hazelnuts. Transfer immediately to a cool plate. Weigh 30 g for the dough and reserve 5 g for garnish.
3. In the bowl of a stand mixer fitted with a dough hook (or a large bowl by hand), combine the bread flour, 30 g toasted milk powder, sugar, yeast, and 5 g fine sea salt. Add the 72 g cooled potato mash, warm milk, egg yolks, and vanilla. Mix until shaggy, then knead on medium-low speed for 6–8 minutes (10–12 minutes by hand) until smooth and pulling cleanly from the sides.
4. Add the softened butter in three additions, kneading 6–8 minutes more until glossy, elastic, and able to stretch thin without tearing (windowpane stage).
5. Shape into a smooth ball, place in a lightly oiled bowl, cover, and bulk-ferment at 26–28°C for 60–75 minutes until doubled in volume.
6. Cut eight 10×10 cm squares of baking parchment and brush them lightly with oil. Deflate the dough gently and divide into 8 equal pieces of 77 g each. Roll each into a taut round, cover, and rest 10 minutes.
7. Press each round gently into a 9 cm disc (about 1.5 cm thick) and stamp out a 3 cm center hole (keep centers to fry as test bites). Place each ring on an oiled parchment square, cover loosely, and proof at 26–28°C for 35–45 minutes until puffy and an indentation springs back slowly.
8. Heat the oil in a heavy Dutch oven or deep pot to 175°C (verified with a digital probe or clip-on thermometer). Lower 2–3 donuts at a time into the oil on their parchment squares; slide the paper out with tongs after 10 seconds. Fry 90–105 seconds per side until deep golden brown with a pale central fry ring and an internal temperature of 91–93°C (keep oil steady between 170–178°C). Transfer to a wire rack set over paper towels and cool for 10 minutes.
9. While the donuts cool, heat the 35 g honey in a small light-colored saucepan over medium heat for 2–3 minutes until foaming rapidly, dark amber, and lightly smoky (150–155°C). Remove from heat immediately and whisk in the crème fraîche and 1 g fine sea salt until smooth. Cool 3 minutes, then whisk in the sifted icing sugar (adding warm water 2–3 g at a time only if too stiff) until thick, glossy, and coating the back of a spoon cleanly.
10. Dip the top of each warm (not hot) donut into the glaze, let excess drip for 5 seconds, place back on the wire rack, and immediately dust lightly with the 5 g reserved toasted milk powder and a tiny pinch of flaky sea salt. Let set 10 minutes before serving.

STORAGE
Best eaten within 4–6 hours while the exterior is delicately crisp and the potato-brioche crumb is cloud-soft. Store airtight at room temperature for up to 24 hours; do not refrigerate.

## Hash

- sha256 entry.txt: `842d3d579e28c42f35f97a4798504e265db393862531c5aba1893d1d17963361`
- sha256 main.ts: `4e3d1b82e77b954501e8355940ddcf0ea081862f2177d866bc7689ea42ed57e9`

## Tes 2x — byte-identik: YA

- Run 1 (cwd dir build) dan Run 2 (cwd `/tmp`, simulasi grader): keduanya
  `wrote /output/entry.txt (4097 chars, verified)`, sha256 entry identik
  `842d3d57…3361`, `cmp` lolos.
- Verifikasi Python: 4.097 karakter, 4.152 byte, 43 baris, 752 kata
  (735 tanpa tanda bullet "-"), tanpa trailing newline, tanpa CRLF.
- main.ts jalan dari cwd lain tetap menulis ke `/output` (outDir hardcoded
  `"/output"`), dan berisi verifikasi baca-balik byte-for-byte di dalam program.
- Grep pola terlarang (`process.cwd`, `__dirname`, `argv[2]`, `OUTPUT_DIR`,
  `rmSync`, `MAKEFUN_OUTPUT_DIR`, `process.env`): **0 hasil**.
- main.ts ditulis fresh dalam 2 pesan terpisah (chunk 1 inti tulis → tes →
  chunk 2 tambah 5 baris kosong antar seksi yang sempat hilang + verifikasi
  baca-balik), API Node (`node:fs`), tanpa argumen, tanpa network.
- Catatan tes: run pertama chunk 1 menghasilkan 4.092 karakter / 38 baris —
  5 baris kosong antar seksi sempat hilang saat penulisan; diperbaiki di
  chunk 2 dan terverifikasi 4.097 karakter / 43 baris (cocok dengan hitungan
  FASE 2 Gemini).

## Duel FASE 2 (Gemini, REPLACE)

- FASE 1 (ChatGPT) FINAL LOCK #7 "Brown Butter Apple Cider Donuts"
  (2.476 kar / 463 kata) DICABUT: tabrakan judul persis dengan 3 resep mapan
  (Lady Behind the Curtain, Barley & Sage, Baker by Nature) + cacat teknis
  (55 g mentega tidak tercantum di daftar bahan, logika NOTE terbalik,
  bahan mentah apple juice bukan cider, rasio glaze 1:3 terlalu encer).
- Penilaian buta FASE 2 (/25): #8 White Miso 21 (#1), #7 Brown Butter 18 (#2),
  #9 Lemon Ricotta 17 (#3).
- Kandidat baru FASE 2: #10 "Burnt Honey & Toasted Milk Potato-Brioche
  Donuts" 24/25, #11 "Toasted Rye, Sour Cream & Burnt Caramel
  Old-Fashioned Donuts" 23/25. Duel: #10 kalahkan #7 (+6), #11 (+1 di grand
  final), dan #8 (+3 di semifinal) — juara #10, runner-up #11.
- Cadangan 1: #11 Toasted Rye (3.669 kar, 670 kata) — opsi goreng tanpa
  ragi/proofing, hanya kalah tipis (-1) di Grand Final.
- Cadangan 2: #8 White Miso Maple Milk Donut (1.360 kar, 270 kata) — opsi
  panggang paling ringkas; bila diaktifkan wajib tambah preheat 180°C dan
  kurangi cairan glaze.
- Cek duplikasi judul persis (web, oleh Gemini): FINAL LOCK #10 0 hit,
  Cadangan 1 0 hit, Cadangan 2 0 hit.

## Batasan cek duplikat

- Blind rounds: leaderboard entries kosong, grep leaderboard tidak bisa
  dipakai; yang dipakai exact-phrase web (0 hasil untuk judul FINAL LOCK).
