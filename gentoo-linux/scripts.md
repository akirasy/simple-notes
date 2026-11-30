---
title  : Scripts
layout : default
parent : Gentoo Linux
---

# {{ page.title }}
{: .no_toc }

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

## Monitor CPU & RAM

```
#!/usr/bin/env bash
set -u

INTERVAL="${1:-10}"
BAR_WIDTH=20

make_bar() {
  local pct="$1"
  awk -v pct="$pct" -v w="$BAR_WIDTH" '
    BEGIN {
      if (pct < 0) pct = 0
      if (pct > 100) pct = 100
      filled = int((pct / 100) * w + 0.5)
      if (filled > w) filled = w
      bar = ""
      for (i = 1; i <= filled; i++) bar = bar "*"
      for (i = filled + 1; i <= w; i++) bar = bar "-"
      printf "[%s]", bar
    }
  '
}

read_cpu() {
  awk '/^cpu[0-9]+/ {
    active = $2 + $3 + $4
    total  = active + $5 + $6 + $7 + $8
    printf "%s %d %d\n", $1, active, total
  }' /proc/stat
}

read_mem() {
  awk '
    /^MemTotal:/     { mem_total = $2 }
    /^MemAvailable:/ { mem_avail = $2 }
    /^SwapTotal:/    { swp_total = $2 }
    /^SwapFree:/     { swp_free  = $2 }
    END {
      mem_used = mem_total - mem_avail
      mem_pct  = (mem_total > 0) ? (mem_used / mem_total) * 100 : 0

      swp_used = swp_total - swp_free
      swp_pct  = (swp_total > 0) ? (swp_used / swp_total) * 100 : 0

      printf "%.1f %.1f %.1f %.1f %.1f %.1f\n",
        mem_used / 1048576, mem_total / 1048576, mem_pct,
        swp_used / 1048576, swp_total / 1048576, swp_pct
    }
  ' /proc/meminfo
}

render() {
  local s1="$1" s2="$2"
  local mem_line
  local used_gib total_gib ram_pct ram_bar
  local swp_used_gib swp_total_gib swp_pct swp_bar

  mem_line="$(read_mem)"
  read -r used_gib total_gib ram_pct swp_used_gib swp_total_gib swp_pct <<< "$mem_line"
  ram_bar="$(make_bar "$ram_pct")"
  swp_bar="$(make_bar "$swp_pct")"

  clear
  printf "** %s **  interval: %ss\n\n" "$(date "+%H:%M:%S")" "$INTERVAL"
  printf "=========== RAM & SWAP ==============\n"
  printf "RAM   %s %5.1f%%\n" "$ram_bar" "$ram_pct"
  printf "      [%.1f / %.1f GiB]\n" "$used_gib" "$total_gib"
  printf "SWP   %s %5.1f%%\n" "$swp_bar" "$swp_pct"
  printf "      [%.1f / %.1f GiB]\n\n" "$swp_used_gib" "$swp_total_gib"
  printf "============== CPU ==================\n"

  while read -r core pct; do
    printf "%-5s %s %5.1f%%\n" "$core" "$(make_bar "$pct")" "$pct"
  done < <(
    awk '
      NR == FNR {
        a1[$1] = $2
        t1[$1] = $3
        next
      }
      {
        da = $2 - a1[$1]
        dt = $3 - t1[$1]
        pct = (dt > 0) ? (da / dt) * 100 : 0
        if (pct < 0) pct = 0
        if (pct > 100) pct = 100
        printf "%s %.1f\n", $1, pct
      }
    ' <(printf '%s\n' "$s1") <(printf '%s\n' "$s2")
  )
}

snap1="$(read_cpu)"
while true; do
  sleep "$INTERVAL"
  snap2="$(read_cpu)"
  render "$snap1" "$snap2"
  snap1="$snap2"
done
```

## SSH activation script

```
#!/usr/bin/bash

# SSH credentials
SSH_KEY=$HOME/.ssh/github

# Activation script
eval "$(ssh-agent -s)"
ssh-add $SSH_KEY
echo "GitHub credentials activated!"
```
