# Noble Hub — overlay image on top of AFFiNE stable.
# Applies rebranding + auth gate at build time. No source rebuild needed.
# Base image is refreshed by referencing :stable tag; upstream releases propagate on next rebuild.

FROM ghcr.io/toeverything/affine:stable

WORKDIR /app

# --- 1. Rebrand text strings across static assets ---
# AFFiNE → Noble Hub (all-caps brand)
# Affine <Word> → Noble Hub <Word> (title-case display, but preserves AffineCloud/AffineCloudModal code identifiers)
# quoted "Affine" / 'Affine' / "AFFINE" → Noble Hub variants
# Also redirect CDN pulls to local (in-repo self-serve).
RUN cd /app/static && \
    find . -type f \( -name "*.js" -o -name "*.html" -o -name "*.json" -o -name "*.css" \) -exec sed -i \
      -e 's/AFFiNE/Noble Hub/g' \
      -e 's/"Affine"/"Noble Hub"/g' \
      -e "s/'Affine'/'Noble Hub'/g" \
      -e 's/"AFFINE"/"NOBLE HUB"/g' \
      -e 's/Affine \([A-Z]\)/Noble Hub \1/g' \
      -e 's|https://prod.affineassets.com/|/|g' \
      {} +

# --- 2. Prepend client-side auth gate to runtime.js ---
# Anonymous visitors are redirected to /sign-in immediately (no Demo Workspace flash).
COPY .docker/noble-hub/auth-gate.js /tmp/auth-gate.js
RUN cd /app/static/js && \
    RUNTIME_FILE=$(ls runtime.*.js 2>/dev/null | grep -v LICENSE | head -1) && \
    if [ -z "$RUNTIME_FILE" ]; then \
      echo "ERROR: runtime.*.js not found in /app/static/js — AFFiNE upstream may have renamed"; exit 1; \
    fi && \
    cat /tmp/auth-gate.js "$RUNTIME_FILE" > "${RUNTIME_FILE}.new" && \
    mv "${RUNTIME_FILE}.new" "$RUNTIME_FILE" && \
    rm /tmp/auth-gate.js && \
    echo "auth gate prepended to $RUNTIME_FILE"

# --- 3. Optional overrides (favicons, custom pages, logos) ---
# Files under .docker/noble-hub/overrides/ get copied over the container's /app/static/
# Empty folder is fine — no files copied.
COPY .docker/noble-hub/overrides/ /app/static/

# Base image already sets ENTRYPOINT + EXPOSE. Nothing else to do.
