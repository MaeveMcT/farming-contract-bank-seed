# Farming Contract Bank Seed

A RuneLite plugin that adds a Farming contract section to the top of the bank when you still need to plant your active contract. The section shows the seed and, for tree contracts, the corresponding sapling. Missing seeds and saplings appear as faded, display-only placeholders with quantity 0; they do not create real bank slots or offer withdrawal actions. Hovering identifies the item, and clicking **Check** reports its name and zero bank quantity in chat. The normal bank ordering remains unchanged below it.

The section is hidden while the contract crop is growing, fully grown, or diseased. Empty, dead, occupied-by-another-crop, and unknown patch states show the section.

Configure a crop for each contract-eligible Farming Guild patch (including separate north and south allotments) to add a **Preplant seeds/saplings** section below the contract section. Each dropdown is limited to crops supported by Farming Guild contracts and defaults to None. Preplant seeds/saplings appear only while their corresponding patch is unplanted, dead, or has already had its health checked, with missing items shown as quantity-0 placeholders. Banked items appear only when visible in the current bank tab; duplicates already in the contract section appear there only. The preplant section also works without an active contract. **Preplant Hespori** is enabled by default and shows a Hespori seed only when its patch is empty (including weeds) or fully grown, never while growing. It can be disabled independently. Spirit tree and anima patches are not included.

Optionally choose compost, supercompost, ultracompost, or a bottomless compost bucket (filled or empty). The default is None. When banked and visible in the current bank tab, compost joins the contract section while contract seeds or saplings are shown; otherwise it appears in the preplant section. Missing seed and sapling placeholders keep their sections visible after those items have been withdrawn. It is shown only when a contract needs planting or a configured preplant patch is ready.

**Highlight preplant patches** outlines ready Farming Guild patches and their configured seeds and saplings in the inventory. Each patch has its own colour (for example, bush is orange), shared by its seed or sapling. If both allotments need the same seed, its outline is split between their two colours. Highlights appear only in the Farming Guild for patches that are unplanted, dead, or have had their health checked (or empty/fully grown for Hespori); they do not require an active contract or banked seeds. The option is on by default.

**Highlight contract patch** outlines the active contract patch and its seed or sapling in the inventory in cyan, even if a different crop is planted there. Both allotments are highlighted for an allotment contract. The contract colour takes precedence over a preplant colour on the same patch. Highlights are hidden when the contract crop is fully grown; this option is on by default and can be toggled independently of preplant highlights. Bank section behavior is unchanged.

Bank sections only change how items are displayed; they do not move them between slots.

## License

BSD 2-Clause License. See [LICENSE](LICENSE).
