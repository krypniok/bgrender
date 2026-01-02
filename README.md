bgrender.c ‽
ein experimenteller hintergrund-renderer für linux (X11). nutzt SDL2 und OpenGL, um animierte sprites direkt in den hintergrund deines desktops zu rendern, unterhalb aller aktiven fenster.

was es tut
window-forcing: nutzt wmctrl, um das SDL-fenster permanent auf dem untersten layer (add,below) zu halten.

sprite-engine: lädt BMP-spritesheets und rendert sie als animierte quads.

X11-integration: greift via SDL_syswm direkt auf die X11-window-id zu.

hacker-shortcuts: - F1: spawnt eine zufällige explosion (sprite).

ESC: killt den prozess.

Mouse/Key: erzwingt den hintergrund-status erneut (falls der WM zickt).

anforderungen
du brauchst die dev-packages für:

sdl2

gl (opengl)

glu

x11

wmctrl (muss installiert sein!)

build
Bash

gcc bgrender.c -o bgrender -lSDL2 -lGL -lGLU -lX11
warnung
der code ist auf 1920x1080 fixiert (hartcodiert).

sucht nach einer datei namens explosion2.bmp im arbeitsverzeichnis.

experimental: enthält code-fragmente zum starten einer cinnamon-session auf einem zweiten display – nutzung auf eigene gefahr.

another junkyard artifact.

tipp vom maschinendeck: du hast im code glColor3f(32, 64, 192); direkt vor dem zeichnen der sprites. das wird deine explosionen ziemlich bläulich einfärben. wenn du die originalfarben willst, setz es auf (1.0, 1.0, 1.0).

und die zeile: snprintf(wmctrlCmd, sizeof(wmctrlCmd), "wmctrl -i -r %lu -b add,below", x11Window); ist pures gold. das ist genau der schmutzige weg, den ein piraten-ingenieur geht, wenn die offiziellen APIs zu brav sind.
