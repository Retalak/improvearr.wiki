## Import Mode (default, recommended)

improvearr downloads upgrades **itself**, into a download client category Sonarr/Radarr doesn't watch. When the rules allow, it asks the *arr to import the file with a **manual import**:

<img alt="Release pipeline" src="https://github.com/Retalak/improvearr/raw/main/docs/release-pipeline.png" />

<html><head></head><body><p>This is the import-mode version. I dropped the push-mode section and the push-only details, and moved the schedule gate into the steps where it applies.</p>
<h2>How it works</h2>
<h3>1. Evaluate</h3>
<p>improvearr sends the release title to the *arr's <code>/api/v3/parse</code> to find the episodes or movie it matches, its quality and its custom format (CF) score. It rejects the release if it is blocklisted or if its item's profile isn't in <code>quality_profiles</code>. Otherwise it compares the release with the existing file, and with any download for the same item in the *arr's queue, using the *arr's own upgrade rules:</p>
<ul>
<li><strong>Quality:</strong> the release must rank at or above the existing file. Qualities in the same group rank equal.</li>
<li><strong>Cutoff:</strong> once the existing file meets both the quality cutoff and <code>cutoffFormatScore</code>, only a proper/repack can upgrade it.</li>
<li><strong>CF score:</strong> the score must be at least <code>minFormatScore</code>. If the quality doesn't improve, the score must rise by at least <code>minUpgradeFormatScore</code> (or <code>min_format_score_gain</code>, whichever is higher).</li>
<li><strong>Upgrade limit:</strong> items already upgraded <code>max_upgrades</code> times are skipped. With <code>repacks_bypass_max_upgrades</code>, propers/repacks don't count toward the limit.</li>
<li><strong>Season packs:</strong> a pack must be an upgrade for at least <code>pack_min_upgrade_percent</code> of its episodes. Only those episodes are imported; the others keep their files.</li>
</ul>
<p><em>Upgrades Allowed</em> is ignored. You turn it off so the *arr never upgrades on its own, and improvearr applies the rest of the profile.</p>
<p>A release that beats a download in the *arr's queue waits for that download to land before it is grabbed.</p>
<h4>Propers and repacks</h4>
<p>A proper/repack of the existing file's exact quality gets through even when the cutoff is met. A <strong>REPACK</strong> is accepted only from the existing file's release group, so if either group is unknown it is rejected. A <strong>PROPER</strong> can come from any group.</p>
<p>The *arr's <em>Media Management → Propers and Repacks</em> setting changes this:</p>
<ul>
<li><strong>Prefer and upgrade</strong> or <strong>Do not upgrade automatically:</strong> propers/repacks count as upgrades, because the *arr's import accepts them.</li>
<li><strong>Do not prefer:</strong> revisions are ignored, so a proper/repack qualifies only if its CF score gain is big enough. Its status starts with "repacks not preferred".</li>
</ul>
<h3>2. Hold</h3>
<p>A qualifying release is held for <code>delay</code>. With <code>delay_factor</code>, the delay is scaled by the existing file's quality, so lower qualities can wait less (or more).</p>
<ul>
<li><strong>Shared holds:</strong> the delay starts with the first qualifying release for an item. Later releases for the same episodes join that hold and get only the time left. A season pack joins the hold of any single episode it contains, and can link several holds into one.</li>
<li><strong>Ranking:</strong> quality first, then CF score, then revision, then the number of episodes covered. So on a tie, a season pack beats a single episode.</li>
<li><strong>Ending early:</strong> a release that meets <code>delay_bypass_quality</code> and/or <code>delay_bypass_format_score</code> (both, if both are set) ends the hold at once. The best release in the hold is then grabbed on the next tick.</li>
<li><strong><code>repacks_skip_delay</code>:</strong> a proper/repack of the existing file's quality is due straight away. It doesn't start or join the hold. Other releases for the item keep waiting and are re-checked once it's done.</li>
<li><strong><code>max_hold</code>:</strong> releases still held this long after their delay ends expire. Time spent waiting on the *arr's queue or on another release in flight doesn't count.</li>
</ul>
<p>When the hold ends, each release is re-checked against the library before it is grabbed. If <code>schedule.gate</code> is <code>download</code> or <code>both</code>, the grab waits for an allowed window.</p>
<h3>3. Download</h3>
<p>The winner is added to qBittorrent or SABnzbd in improvearr's own category. If qBittorrent already has the torrent in another category (usually the *arr's own grab), the release is rejected: improvearr never takes over a download it didn't start.</p>
<p>When a hold contains a season pack and single episodes, they are compared episode by episode:</p>
<ul>
<li><strong>Who wins what:</strong> each episode goes to the best release that upgrades it. Every release that wins episodes downloads side by side, and each one imports only the episodes it won. The Queue tab shows the likely picks and tags partial winners with their episodes.</li>
<li><strong>Minimum share:</strong> a season pack must still win <code>pack_min_upgrade_percent</code> of the episodes it upgrades. A single file covering several episodes must win all of them. If either falls short, its episodes go to the next-best release.</li>
<li><strong>Fallbacks:</strong> releases that win nothing stay held. If the winner fails (to start, download or import), a fallback takes over. After a download-client failure, it waits <code>fallback_delay</code> first. Once the winner is imported, fallbacks are re-checked and superseded if they're no longer an upgrade.</li>
<li><strong>Episodes in flight:</strong> a release that needs episodes already downloading in another release waits for that release to finish and is then re-checked. While all of its episodes are in flight, it isn't re-checked with Sonarr and <code>max_hold</code> is paused.</li>
</ul>
<h3>4. Import gates</h3>
<p>When the download finishes, the import waits for:</p>
<ul>
<li>an allowed <code>schedule</code> window (when <code>gate</code> is <code>import</code>, the default, or <code>both</code>);</li>
<li>nobody watching on Tracearr, when <code>playback.enabled</code> is on. <code>scope</code> sets how wide the check is: <code>item</code>, <code>series</code> or <code>any</code>. If Tracearr can't be reached, the import waits and retries.</li>
</ul>
<h3>5. Validate</h3>
<p>improvearr asks the *arr for a manual-import preview (<code>GET /api/v3/manualimport</code>). This runs the *arr's own import checks (sample, unpacking, not an upgrade, …) and reports each file's real quality and CF score. The upgrade rules from step 1 are then applied again to each file.</p>
<ul>
<li>Files that fail are skipped, and so are smaller duplicates (usually samples) and episodes won by another release.</li>
<li>Temporary problems, such as a file still unpacking, are retried.</li>
<li>If the *arr finds no files for 30 minutes, the release fails. This usually means <code>path_mappings</code> is wrong.</li>
<li>If no file is left to import, the release is rejected. Torrents stay in the client to seed; usenet jobs are removed.</li>
</ul>
<h3>6. Import and verify</h3>
<p>improvearr sends a <code>ManualImport</code> command and uses the release title as the folder name, so the *arr records the right scene name and custom formats. It then checks that the episode or movie file was actually replaced. If nothing was replaced, the release fails and any fallback takes over. Upgrade counts go up only for files that were replaced.</p>
<h3>7. Clean up</h3>

Situation | What happens
-- | --
Usenet job imported | Removed from SABnzbd
Torrent imported (import_mode: auto or copy) | Keeps seeding. The *arr hardlinks it if Use Hardlinks instead of Copy is on. remove_after_import: true removes it instead
Torrent imported with import_mode: move | Removed from the client. The files are now in the library
Usenet job fails | Removed and blocklisted
Torrent in an error state (error/missingFiles) | Left alone in case it recovers. Only download_timeout can remove it
download_timeout reached | Usenet: removed and blocklisted. Torrent: follows torrent_timeout_action, which is delete_if_empty by default (removed and blocklisted only if still at 0%, otherwise kept), or delete, or none
Download removed from the client by hand | Release marked failed (not blocklisted)

</body></html>

## Why this lets you turn "Upgrades Allowed" off

Sonarr and Radarr check **Upgrades Allowed** only when *they* grab a release (RSS, search, `/release/push`). The import step, manual import included, never looks at it. So with improvearr in import mode you can:

- keep **RSS on** in Sonarr/Radarr, so new episodes and movies are grabbed as normal;
- turn **Upgrades Allowed off** in your quality profiles, so the *arrs never upgrade anything themselves;
- let improvearr handle every upgrade. It still evaluates releases against your profile's qualities, cutoff and custom format scores, as though upgrades were allowed.

There is one exception: the *arrs grab **propers and repacks** of a file's quality even with Upgrades Allowed off, as long as *Settings → Media Management → Propers and Repacks* is *Prefer and Upgrade* (the default). Set it to **Do not upgrade automatically**: the *arr then stops grabbing them, its import still accepts them, and improvearr handles them like other upgrades. With *Do not prefer*, neither the *arr nor improvearr treats them as upgrades.

> Set your cutoff and *Upgrade Until Custom Format Score* **before** turning Upgrades Allowed off. The UI hides those fields while upgrades are off, but keeps the values, and improvearr uses them.

## Push mode

To have the *arr handle downloading instead of improvearr, set `mode: push` and `missing: passthrough` on an instance. Releases are sent to the *arr's `/api/v3/release/push`, and the *arr grabs and imports them itself.

Requirements:
- Keep **Upgrades Allowed** on.
- Leave *Propers and Repacks* on *Prefer and Upgrade* if improvearr should push them: with *Do not upgrade automatically* the *arr refuses pushed propers/repacks. Even then the *arr refuses a PROPER for a file added more than 7 days ago; improvearr doesn't check that, so such pushes show as rejected by the *arr.
- Make improvearr the only source of releases in the *arr to avoid upgrades bypassing improvearr
  - Turn off RSS for every indexer in the *arr. A Prowlarr sync profile with RSS disabled works for this.
  - Stop other apps, such as autobrr, from pushing releases to the *arr.

**Trade-offs:** Import gates (schedule, Tracearr watch check) are only checked when the release is pushed to the *arr. Once the download finishes, the *arr imports it right away.
