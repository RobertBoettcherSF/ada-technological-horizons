# Ada Technological Horizons

Interactive explorations of themes from Stanisław Lem’s *Summa Technologiae*: the mathematics is plain Ada, compiled to WebAssembly, and the browser draws the pictures.

This is original educational software, not an official edition or an endorsed adaptation.

**[Open the live demo][demo]** (release 0.1.37)

![Schematic spectra of the Sun and a technetium star. The yellow marks are only on the star.](docs/review/spectrum-desktop.png)

## Explore

Stars and their spectra are in **[A Metatheory of Miracles][miracles]**. Each link opens that part of the demo.

| Chapter | What you can do |
| --- | --- |
| **[A Metatheory of Miracles][miracles]** | A schematic spectrum sets the Sun beside a technetium star, and names stars where that element has been reported. |
| [Formulating the Method: energy][energy] | Earthly energy grows for 2,500 years, from a city, to the Earth, to a shell around the Sun. |
| [Formulating the Method: hearing a star][hear] | A dish hears a nearby transmitter. Drag the star farther and the beacon fades. |
| [Statistics of Cosmic Civilisations][statistics] | A galaxy blinks with how many civilisations are awake, and four fates give a mean lifetime. |
| [Cosmic Catastrophism][colony] | A few long-lived civilisations remain, and a colony hops across the galaxy. |
| [Human Uniqueness][sixes] | One throw of ten sixes is rare. With enough players, or enough cod eggs, someone almost surely succeeds. |
| [Return to Earth: doubling][growth] | A quantity that keeps doubling, drawn from a starting year you choose. |
| [Return to Earth: the lottery][lottery] | Some tickets win and the rest are blank. See the average number of prizes, and the chance of winning nothing. |
| [The Megabit Bomb][megabit] | Discoveries double every 30 years and a researcher index every 10. The page follows both and divides them. |
| [Teletaxy and Phantomultiplication][teletaxy] | How long a signal at the speed of light takes to arrive, and how long a reply takes to come back. |
| [Cultivating Information][choice] | How many yes-or-no answers it takes to name a sequence of coin tosses, die rolls, or letters. |
| [Constructing Life][life] | How much information fits in a stretch of time, from a printed page to a much faster rate. |
| [Dilemmas][dilemmas] | Three opening parts on the limits of forecasting. Planned reading, with nothing to calculate yet. |
| [Two Evolutions][evolutions] | Biological evolution set beside technological change. Planned reading. |
| [Prolegomena to Omnipotence][prolegomena] | What a constructor could and could not control. Planned reading. |
| [Conclusion][conclusion] | The close of the main argument. No essay here in this release. |
| [Afterword][afterword] | A later look back, in two parts. |

The energy picture and the radio dish share one page. The blinking galaxy and the four fates share one page. The doubling curve and the lottery share one page. Other sections inside these chapters are named on the demo and are still planned reading.

## How it works

Ada does the maths. JavaScript draws the page. The page can be read in English, German, Spanish, French, or Polish.

## Run locally

On Ubuntu 24.04:

```bash
sudo apt-get install gnat gprbuild llvm-16 lld-16 curl ca-certificates python3
bash tools/build.sh
python3 -m http.server 8765 --directory dist
```

Open <http://127.0.0.1:8765/>. `bash tools/test.sh` rebuilds and runs the checks. Compiler pins are in [docs/TOOLCHAIN.md](docs/TOOLCHAIN.md).

## Status

Release 0.1.37. Ada’s numbers are checked against the same program outside the browser; the record is [docs/VERIFICATION.md](docs/VERIFICATION.md). The pictures are teaching illustrations.

## Licence

No licence has been chosen for this code. Do not treat the repository as open source. The WebAssembly file also contains the GNAT run-time from AdaWebPack, covered by the GNU General Public License with the GCC Runtime Library Exception. That exception applies to the embedded run-time, not to the Ada, HTML, CSS, or JavaScript written for this project.

What changed in each version is in [CHANGELOG.md](CHANGELOG.md).

[demo]: https://rawcdn.githack.com/RobertBoettcherSF/ada-technological-horizons/1c5ab1f82cfd4623df6862eda4eb18b8d01efbd5/dist/index.html
[miracles]: https://rawcdn.githack.com/RobertBoettcherSF/ada-technological-horizons/1c5ab1f82cfd4623df6862eda4eb18b8d01efbd5/dist/index.html#cosmic-civilisations/a-metatheory-of-miracles
[energy]: https://rawcdn.githack.com/RobertBoettcherSF/ada-technological-horizons/1c5ab1f82cfd4623df6862eda4eb18b8d01efbd5/dist/index.html#cosmic-civilisations/formulating-the-method
[hear]: https://rawcdn.githack.com/RobertBoettcherSF/ada-technological-horizons/1c5ab1f82cfd4623df6862eda4eb18b8d01efbd5/dist/index.html#cosmic-civilisations/formulating-the-method
[statistics]: https://rawcdn.githack.com/RobertBoettcherSF/ada-technological-horizons/1c5ab1f82cfd4623df6862eda4eb18b8d01efbd5/dist/index.html#cosmic-civilisations/statistics-of-cosmic-civilisations
[colony]: https://rawcdn.githack.com/RobertBoettcherSF/ada-technological-horizons/1c5ab1f82cfd4623df6862eda4eb18b8d01efbd5/dist/index.html#cosmic-civilisations/cosmic-catastrophism
[sixes]: https://rawcdn.githack.com/RobertBoettcherSF/ada-technological-horizons/1c5ab1f82cfd4623df6862eda4eb18b8d01efbd5/dist/index.html#cosmic-civilisations/human-uniqueness
[growth]: https://rawcdn.githack.com/RobertBoettcherSF/ada-technological-horizons/1c5ab1f82cfd4623df6862eda4eb18b8d01efbd5/dist/index.html#intellectronics/return-to-earth
[lottery]: https://rawcdn.githack.com/RobertBoettcherSF/ada-technological-horizons/1c5ab1f82cfd4623df6862eda4eb18b8d01efbd5/dist/index.html#intellectronics/return-to-earth
[megabit]: https://rawcdn.githack.com/RobertBoettcherSF/ada-technological-horizons/1c5ab1f82cfd4623df6862eda4eb18b8d01efbd5/dist/index.html#intellectronics/the-megabit-bomb
[teletaxy]: https://rawcdn.githack.com/RobertBoettcherSF/ada-technological-horizons/1c5ab1f82cfd4623df6862eda4eb18b8d01efbd5/dist/index.html#phantomology/teletaxy-and-phantomultiplication
[choice]: https://rawcdn.githack.com/RobertBoettcherSF/ada-technological-horizons/1c5ab1f82cfd4623df6862eda4eb18b8d01efbd5/dist/index.html#creating-worlds/cultivating-information
[life]: https://rawcdn.githack.com/RobertBoettcherSF/ada-technological-horizons/1c5ab1f82cfd4623df6862eda4eb18b8d01efbd5/dist/index.html#a-lampoon-of-evolution/constructing-life
[dilemmas]: https://rawcdn.githack.com/RobertBoettcherSF/ada-technological-horizons/1c5ab1f82cfd4623df6862eda4eb18b8d01efbd5/dist/index.html#dilemmas
[evolutions]: https://rawcdn.githack.com/RobertBoettcherSF/ada-technological-horizons/1c5ab1f82cfd4623df6862eda4eb18b8d01efbd5/dist/index.html#two-evolutions
[prolegomena]: https://rawcdn.githack.com/RobertBoettcherSF/ada-technological-horizons/1c5ab1f82cfd4623df6862eda4eb18b8d01efbd5/dist/index.html#prolegomena-to-omnipotence
[conclusion]: https://rawcdn.githack.com/RobertBoettcherSF/ada-technological-horizons/1c5ab1f82cfd4623df6862eda4eb18b8d01efbd5/dist/index.html#conclusion
[afterword]: https://rawcdn.githack.com/RobertBoettcherSF/ada-technological-horizons/1c5ab1f82cfd4623df6862eda4eb18b8d01efbd5/dist/index.html#afterword
