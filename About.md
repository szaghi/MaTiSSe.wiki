+ MaTiSSe.py is a very simple and stupid (KISS) presentation maker based on simple `markdown` syntax producing high quality first-class html/css presentation with great support for scientific contents;
+ MaTiSSe.py is **NOT** *WYSIWYG*: it converts your sources to high quality html presentation with the same approach of LaTeX typesetting;
+ MaTiSSe.py is tailored to scientific contents (equations, figures, tables, etc...);
+ MaTiSSe.py is a Command Line Tool;
+ MaTiSSe.py is a Free, Open Source Project.

#### Team Members
* Stefano Zaghi, aka _szaghi_ <https://github.com/szaghi>

##### Contributors
* Ronojoy Adhikari, aka _ronojoy_,  <https://github.com/ronojoy>;
* ... be the next! More details can be found in [[CONTRIBUTING]].

### Why?

There are tons of markdown (or similar source) to html presentation tools. In a non-special order (limiting to some GitHub hosted projects):

+ [Cleaver](https://github.com/jdan/cleaver);
+ [Impressor](https://github.com/scommab/impressor);
+ [imark](https://github.com/SweetyCoder/imark);
+ [Hekyll](https://github.com/NgaNguyenDuy/hekyll);
+ [mdpress](https://github.com/egonSchiele/mdpress);
+ [Jekyller](https://github.com/shower/jekyller);
+ [reveal-ck](https://github.com/jedcn/reveal-ck);
+ [jekyll-reveal](https://github.com/dploeger/jekyll-revealjs);
+ [jekyll-slides](https://github.com/bleonard/jekyll-slides);
+ [Markdown Presenter](https://github.com/jsakamoto/MarkdownPresenter);
+ [Markdown2impress](https://github.com/tsucchi/ruby-markdown2impress);
+ [Landslide](https://github.com/adamzap/landslide);
+ [remark](https://github.com/gnab/remark);
+ [Hovercraft](https://github.com/regebro/hovercraft);
+ [Flowtime.js](https://github.com/marcolago/flowtime.js).

#### Why yet another presenter?

Because other tools are designed for _hackers_ for producing short, essentially **not structured** presentation. For high quality scientific presentations we need more, thus MaTiSSe.py born!

MaTiSSe.py should:

* use simple markdown source to produce high-quality html-based presentation;
* support for structured, long presentations:
    + presentation metadata;
    + sections and subsections;
    + helpers, e.g TOC, countdown timer, navigation-controls, etc...;
* support for non structured, short and impressive presentations;
* support for LaTeX equations, both off and online;
* support for scientific contents:
    + figure environment fully customizable;
    + note environment fully customizable;
    + code environment fully customizable;
* support for multimedia contents:
* support for easy theming:
    + the user should be able to easily create complex theme without any or with a very poor knowledge of html/css;
* provide an output quality comparable to LaTeX-beamer standard, but:
    + be faster than LaTeX compilation;
    + be easier than LaTeX programming;
* support cool effects as the modern _prezi_-like tools have.

If you like these features give a try to MaTiSSe.py, continue to read!

#### For whom?

Let me be clear: MaTiSSe.py is designed for **scientific researchers**, _at least the brave ones_, being used to write presentation with _LaTeX-beamer_ or other no *WYSIWYG* presentation makers. Do not you aspect a *Powerpoint* like tool: MaTiSSe.py is a converter that parses a *markdown* (extended) source and produce high-quality html presentation, very similar to  LaTeX-beamer that parsing a tex source generates a high-quality pdf presentation.

_LaTeX_ is great, but some drawbacks can be highlighted:

1. the compilation of an even small presentation can be _time consuming_;
2. LaTeX _programming_ can be very inflexible frustrating the user;
3. the pdf output has great quality, but it behaves not so well with multimedia content (especially if the Adobe Reader is not available);
4. it is rather complicated to introduce _prezi_-like effects.
5. themes handling is very cumbersome, i.e. inner/outer themes handling can be a nightmare;

MaTiSSe.py is designed for scientific researchers that want retain the best of _LaTeX-beamer_ and _prezi_ worlds together overcoming the above listed drawbacks.

### Documentations

MaTiSSe.py documentations is hosted on GitHub. The [wiki](https://github.com/szaghi/MaTiSSe/wiki) and the [README](https://github.com/szaghi/MaTiSSe) are the main documentation resources. Some documentations can be found into the getting started example hosted on the GitHub [pages](http://szaghi.github.io/MaTiSSe/#/slide-1).
