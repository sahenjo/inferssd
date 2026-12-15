## Experimental PLE warmer A/B test

Only the exact value `1` disables background PLE warmer construction. Unset, empty, and all other values preserve existing behavior. Demand reads, error handling, KV reclamation, and security settings remain unchanged.

### Before (A) — default

```powershell
Remove-Item Env:INFERSSD_EXPERIMENTAL_DISABLE_PLE_WARMER -ErrorAction SilentlyContinue
```

Run the selected GGUF with the same InferSSD binary in a fresh process. Use the same exact checkpoint for both runs; Q4 and IQ2 are separate experiments.

### After (B) — warmer disabled

```powershell
$env:INFERSSD_EXPERIMENTAL_DISABLE_PLE_WARMER = '1'
```

Repeat the identical command in a fresh process. Match the model, prompt, context length, token limit, seed, sampling settings, and initial cache conditions. Avoid `--ssd-decode-probe`, which already skips warming.

### Memory guard and correctness

On the 16 GiB HP, monitor available RAM, committed memory, and paging. Keep existing memory safeguards enabled. Stop if memory pressure threatens system responsiveness. Record completion, peak memory, elapsed time, and errors for each run. Compare generated tokens under deterministic settings where possible and check for truncated or corrupted output.

### Reset

```powershell
Remove-Item Env:INFERSSD_EXPERIMENTAL_DISABLE_PLE_WARMER -ErrorAction SilentlyContinue
```

Restart inference to restore the default.

### Limitations

Disabling warming may reduce background page-cache pressure or increase demand-read latency. It does not explicitly evict existing cached pages, change the model, or guarantee Q4 completion. No build, test, or benchmark results are claimed.
