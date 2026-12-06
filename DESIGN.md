# Design

World: the site is 김재훈's 2026 annual report (연차보고서). Each view is a chapter in the contents sidebar (01 현황 요약 to 06 연락).

## Color (restrained: neutrals plus one accent)
- paper #FFFFFF, canvas #F3F4F6, ink #14171C, ink2 #474D57, ink3 #626873, line #D9DCE1, line2 #E9EBEE
- report blue #1F3FB0 (hover/dark #172F86, tint #E8ECF8): highlight figures, primary buttons, chart step line, active chapter
- gold #8F6206 (tint #F6EED9): awards only

## Type
- SUIT Variable (self-hosted, fonts/SUIT-Variable.woff2) for all Korean text.
- Archivo Variable (fonts/Archivo-Variable.woff2), semi-condensed (font-stretch 82-85%), weight 700-780, tabular: highlight figures, chapter numbers, dates.
- Headline 30-48px / 800 / -0.035em. Section heads 17-19px / 700 with "도표 n" or "표 n" in blue Archivo.

## Structure and components
- Section heads sit on a 2px ink rule; tables and lists use 1px hairlines. Radii 2-4px, no shadows.
- Highlights row: four figures divided by vertical hairlines, footnote marks 1) 2) 3) resolved in a "주" block at the bottom.
- Exhibits carry a source line: "주: ... 자료: ...".
- Buttons: solid blue (primary), outlined ink (secondary), blue-tint (tertiary in project cards).

## Motion
One moment only: the chart's step line draws in on first load (1.1s, ease-out), off under reduced motion.
