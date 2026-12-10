    Local models pad. The hedge counter in this harness exists because padding is a style failure, not a knowledge failure — so it can't be fixed by picking a bigger model, and this run shows exactly that.

    ai_engine pairs two models on one machine: a generator produces a draft, a critic scores it against one of three lenses (conciseness, technical, objectivity), and the generator rewrites until the score clears the pass mark or the loop budget runs out. Nothing leaves the box; the model list is read from a running Ollama instance, not a config file.

    The harness runs the whole cross-product — 8 generators × 7 critics × 3 lenses = 168 cases — with a live ETA, resume, per-case CSV, and a VRAM purge on completion.

    First full result: 168 cases, 164 pass, mean 84.1, 6 h 51 m. Generator identity is nearly irrelevant — eight models spanning 3B to 12B landed inside a 2.6-point band, and the 3-billion model scored 84.0. Critic identity is where the money goes: mean loops range from 1.00 to 3.10, wall-clock from 82 s to 248 s per case, and all four non-passing cases ran under two specific critics. Choosing the editor matters more than choosing the author.
