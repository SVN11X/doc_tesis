[Lee esta página en español](README.md)

# A robot that explores indoor spaces and draws their map

This is the Electronic Engineering thesis about a small robot that travels an enclosed space on its own.

![Side view of the prototype: a black robot with a rounded base and a sensor on top.](figures/05-implementation/prototype-left-side.jpg)

## The idea in one minute

You want the map of a room and there is none. Someone would have to measure it by hand or drive a robot all over it.

The prototype of this thesis tries to do it alone:

1. **🤖 It explores** the areas it does not know yet.
2. **🗺️ It draws** the map while it moves.
3. **✅ It finishes** when it finds no more areas to discover.

![The robot travels the indoor space, draws a map and stops when there is no unknown area left.](docs/images/what-the-robot-does.en.svg)

In the real tests, five of six explorations produced a valid map. These are few repetitions, so they do not prove that it always works.

## Words you will find

| Word | What it means |
| --- | --- |
| Thesis | The written work that closes a university degree. |
| Prototype | The first version that is built, to test the idea. |
| LiDAR | A sensor that measures distances with a laser. |
| ROS 2 | A set of free programs to build robots. |
| LaTeX | A system to write documents as text and turn them into a PDF. |

## Quick start

To read the thesis you install nothing: open [the submitted PDF](docs/submitted/thesis-corrected-v2.pdf), written in Spanish. The slides and script of the defense are in [docs/defense/final](docs/defense/final).

To build the PDF you need [Git](https://git-scm.com/downloads), [Git LFS](https://git-lfs.com/), a TeX distribution with XeLaTeX (MiKTeX or TeX Live) and the Arial font. On Windows, Strawberry Perl is also used.

```bash
git clone https://github.com/SVN11X/doc_tesis
cd doc_tesis
git lfs pull
latexmk -r content/latexmkrc -cd content/main.tex
```

When it ends, `main.pdf` appears in the `content` folder.

## One step further: what happens inside

![A laser sensor measures distances, a small computer builds the map and decides, and a board moves the wheels.](docs/images/how-it-works.en.svg)

A laser sensor measures distances. A small computer, a Raspberry Pi 4, builds the map with ROS 2 and picks the next goal. An Arduino Nano board moves the wheels. Before the real tests there is a copy of the robot in a simulator.

## Go deeper

| If you want to | Read |
| --- | --- |
| See the folders, the build and the grade of the defense | [Reference](docs/reference.md) |
| Understand how it is built | [How it works](docs/how-it-works.md) |
| See the code of the robot | [ros2-indoor-exploration-robot](https://github.com/SVN11X/ros2-indoor-exploration-robot) |
| Understand the thesis interactively | [tesis_explain](https://svn11x.github.io/tesis_explain/) |

## Contributing

Open a task in the Issues tab. The rules are in [AGENTS.md](AGENTS.md).

## License

[CC BY 4.0](LICENSE), which allows sharing and adapting the material if you credit the author. Images of others have their own terms, described in the [credits](docs/credits.md).
