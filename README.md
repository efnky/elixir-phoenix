# elixir-phoenix

Bölüm 1 — Framework / proje tipi. **Saf mix (Dockerfile YOK).**

Phoenix uygulaması (`mix.exs`'te `:phoenix`). Beklenen: komuta `mix.exs` içinde "phoenix"
görüp `Framework=Phoenix` tespit eder. Bu blok saf-mix olduğundan asıl gözlem komuta'nın
Dockerfile'sız Elixir'e ne yaptığı (Kaniko mix auto-gen mi, Dockerfile önerisi mi, Paketo mu).
Build/port/statik-asset hedefleri build başarılı olursa ölçülebilir.

- Dil/Framework: Elixir 1.20 / Phoenix 1.7.18 (LiveView altyapısı dahil, ana sayfa controller)
- Bağımlılık: Phoenix + esbuild/tailwind (statik asset); DB yok (`--no-ecto`)
- Mimari: Monolit
- Build path: Dockerfile yok — komuta davranışı gözlemlenecek
- Port: Phoenix default 4000 (endpoint `PORT` env okur)
- Dockerfile: yok
