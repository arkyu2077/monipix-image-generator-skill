# Monipix AI Image Generator — Specialized Workflows

## 1. Native 4K Hero & Brand Visuals

Use when the user needs a crisp storefront hero banner, editorial photograph, product campaign visual, or typography-heavy poster.

1. **Optional reference upload**: If the user attached a product, style, or layout reference image, call `upload_reference_image` first and pass `reference_image_url`. Skip upload for pure text-to-image requests.
2. **Choose model & framing**:
   - `nano-banana-2-1` (default, 1K/2K/4K): best all-around flagship for photorealism, crisp in-image typography, and studio lighting.
   - `nano-banana-pro` (1K/2K/4K): best for complex editorial layouts and dense typography.
   - `gpt-image-2`: best for strict prompt adherence or batch variations (`count` 1–4; omit `aspect_ratio: "auto"`).
   - `seedream-4-5` (2K/4K): cost-effective native 4K art and commercial photography.
   - Use `16:9` for web hero headers, `4:5` or `3:4` for social feed posts, `9:16` for vertical stories, and `1:1` for product tiles.
3. **Structure a concrete prompt**: Order subject → material/finish → environment → lighting direction → camera lens/composition → color palette → constraints (no watermarks or unrequested text).

## 2. Draft-First → Flagship-Final Workflow

Use when the user is still exploring layout, lighting, or creative direction and wants to conserve credits before rendering native 4K.

1. **Rapid low-credit draft**: Start with `nano-banana-2-lite` (`1K`) or `seedream-5-5` (`1K`/`2K`) to test composition and color harmony.
2. **Refine prompt**: Lock in the subject placement, surface textures, and framing based on the draft output.
3. **Final 4K render**: Once the user confirms the direction, quote with `quote_image` or render the final native 4K asset with `nano-banana-2-1`, `nano-banana-pro`, or `seedream-4-5`. Respect `pollAfterSeconds` and `nextAction` when checking `get_image_status`.
