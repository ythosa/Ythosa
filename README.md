## Hi, I’m Ruslan <img src="./wave.gif" width="25" alt="👋">

I lead the backend team for **internal chat and video conferencing** at [Ozon Tech](https://github.com/ozontech). I write Go, tune PostgreSQL, and build AI tools for code reviews and releases.

### A few pull requests I’m proud of

- [Jitsi](https://github.com/jitsi/jicofo/pull/1365) — The server was online, but calls wouldn’t start. I traced the problem to a startup race and fixed it upstream.
- [Excelize](https://github.com/qax-os/excelize/pull/2584) — Changing the title of a 100 MiB spreadsheet took **1.6 GiB** of RAM. My patch cut peak usage to **219 MiB** in a local benchmark.
- [Go gRPC middleware](https://github.com/grpc-ecosystem/go-grpc-middleware/pull/828) — I fixed a data race in `Context()` during stream retries.

For fun, I built [Pukiclang](https://github.com/ythosa/pukiclang), a tiny language with closures, a Go interpreter, and a cat that greets you in the REPL.

[Get in touch](https://ythosa.github.io/)
