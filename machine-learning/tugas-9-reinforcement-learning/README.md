# Tugas Praktikum Reinforcement Learning

Project RL bebas. Yang kupilih: **agent Q-learning yang belajar kebijakan page replacement** — agent menjadi "OS" yang memutuskan halaman mana dibuang dari cache, dilatih melawan workload memori sintetis (Zipf + scan + cyclic loop), lalu dibandingkan dengan LRU, FIFO, MRU, dan Random.

## Tugas - RL Page Replacement

**File notebook:** `RL_PageReplacement_5054251005.ipynb`
**Dependency:** numpy + matplotlib saja (tanpa torch/GPU, jalan di CPU)

### Highlight hasil

| | Agent (Q-learning) | LRU | FIFO | MRU |
|---|---|---|---|---|
| Workload campuran | **0.670** | 0.524 | 0.601 | 0.304 |
| Fase loop C+1 (thrash) | **0.908** | 0.000 | 0.000 | 0.937 |
| Fase Zipf murni | 0.701 | 0.748 | 0.695 | 0.470 |

Agent belajar sendiri: LRU saat LRU benar, eviksi MRU saat loop/scan — tanpa diberi tahu aturannya.

### Cara menjalankan

```bash
../../.venv/bin/jupyter lab RL_PageReplacement_5054251005.ipynb
# atau run semua sel dari menu Runtime
```

### Yang masih harus kulakukan (checklist)

- [ ] Isi link video YouTube (unlisted) di baris pertama notebook
- [ ] Tulis kesimpulan dengan kata-kata sendiri (poin pemandu sudah ada di notebook)
- [ ] Rekam presentasi ≤ 5 menit
- [ ] Upload unlisted → tempel link → kumpulkan
