# DAPHNE Hardware Architecture Note

Build:

```sh
make
```

The document uses TikZ-native diagrams. This keeps the figures editable in
`main.tex` and avoids external SVG/PDF dependencies.

Current grouped-resource result captured in the note:

- firmware branch: `marroyav/grouped-hermes-resource-build-candidate`
- commit: `e5e2d70`
- evidence bundle:
  `/nfs/home/marroyav/fnal-sync/grouped-hermes-resource-build-e5e2d70-20260515`
- local report mirror:
  `/Users/marroyav/fnal-sync/grouped-hermes-resource-build-e5e2d70-20260515`
- initial board smoke: DAPHNE-15 loaded the grouped `e5e2d70` PL payload,
  services started, the V2 control path responded, AFE alignment succeeded,
  and all-channel input spy-buffer dumps returned nonzero samples. Hermes
  UDP/readout stress remains pending.
