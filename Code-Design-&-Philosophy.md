The goal is a collection of extensible ComputerCraft widgets with a small in-repo graphics layer (`imevul/ui/lib/graphics.lua`). The library is more opinionated than raw `term` calls: common controls, a clear hierarchy, and a structure that makes new components straightforward.

Imevul UI uses ordinary object-oriented pieces: components, inheritance, and a parent/child tree. Events and constructor callbacks are the way you talk to those components.
