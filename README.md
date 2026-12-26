# Bash scripting exercises

Short **Bash** scripts from an introduction to the Unix command line: generating data, joining files, and searching and editing text with `grep`, `awk` and `sed`.

| Script | What it does |
|---|---|
| `random.sh` | Prints 10 random numbers |
| `maker.sh N` | Runs `random.sh` 100 times, cleans the output with `sed` and saves it as `rand_N.dat` |
| `conc.sh` | Joins `rand_0.dat` to `rand_4.dat` into `joint.dat` |
| `count.sh` | Counts the users whose line starts with "J" |
| `search.sh` | Chains `grep` filters by name, domain and company |
| `searchjp.sh` | Searches for two names with additional filters |
| `replace.sh` | Replaces "mastercard" with "Mastercard" using `awk` |

## Usage

```bash
chmod +x *.sh
./maker.sh 0
```

`count.sh`, `search.sh` and `searchjp.sh` use fixed paths (`~/Fisica_Computacional/Tareas/...`), so edit the path before running them elsewhere.

The CSV files hold sample data with `example.com`-style addresses.
