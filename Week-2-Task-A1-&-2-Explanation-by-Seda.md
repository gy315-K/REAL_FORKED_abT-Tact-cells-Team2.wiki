<html><head></head><body><h1>📘 Task A1 &amp; A2: Distance to TSS and Signal Intensity — Full Explanation for Team</h1>
<p>This document explains everything we did in Tasks A1 and A2. 
</p>
<hr>
<h2>🧭 Goal</h2>
<p>We want to find out whether the distance of ATAC-seq peaks to the <strong>nearest Transcription Start Site (TSS)</strong> has any relationship with their <strong>accessibility signal</strong>. This involves two tasks:</p>
<ul>
<li>
<p><strong>Task A1</strong>: Compute distance of each peak to the closest TSS.</p>
</li>
<li>
<p><strong>Task A2</strong>: Analyze the relationship between peak signal and distance to TSS.</p>
</li>
</ul>
<hr>
<h2>✅ Task A1 – Compute Distance to TSS (TSS Assignment)</h2>
<h3>Step 1: Load the RefFlat Gene Annotation File</h3>
<pre><code class="language-python">ref = pd.read_csv("refFlat", sep="\t", header=None)
</code></pre>
<ul>
<li>
<p>This file tells us where all genes start and end.</p>
</li>
<li>
<p>It doesn't come with column names, so we add them manually:</p>
</li>
</ul>
<pre><code class="language-python">ref.columns = [
    "gene_name", "transcript_name", "chrom", "strand",
    "tx_start_5prime", "tx_start_3prime",
    "cds_start", "cds_end",
    "exon_count", "exon_starts", "exon_ends"
]
</code></pre>
<h3>Step 2: Extract the Strand-Aware TSS</h3>
<pre><code class="language-python">ref["tss"] = ref.apply(
    lambda row: row["tx_start_5prime"] if row["strand"] == "+" else row["tx_start_3prime"],
    axis=1
)
</code></pre>
<ul>
<li>
<p>Genes can be on the forward (+) or reverse (-) strand.</p>
</li>
<li>
<p>Depending on the strand, the "start" of the transcript changes.</p>
</li>
</ul>
<h3>Step 3: Create TSS Table (Chrom + TSS)</h3>
<pre><code class="language-python">tss_table = ref[["chrom", "tss"]].copy()
</code></pre>
<ul>
<li>
<p>We'll match peaks to TSSs by chromosome.</p>
</li>
</ul>
<hr>
<h3>Step 4: Load the ATAC-seq Peaks</h3>
<pre><code class="language-python">peaks = pd.read_csv("ATAC-seq/refined_ATAC.csv")
</code></pre>
<ul>
<li>
<p>This contains all the ATAC-seq peaks from ImmGen.</p>
</li>
<li>
<p>We define the peak "center" as its <code inline="">Summit</code>:</p>
</li>
</ul>
<pre><code class="language-python">peaks["peak_center"] = peaks["Summit"]
</code></pre>
<ul>
<li>
<p>Then keep only useful columns for now:</p>
</li>
</ul>
<pre><code class="language-python">peaks = peaks[["ImmGenATAC1219.peakID", "chrom", "peak_center"]].copy()
</code></pre>
<h3>Step 5: Build Fast Lookup for Each Chromosome</h3>
<pre><code class="language-python">tss_dict = {
    chrom: np.sort(group["tss"].values)
    for chrom, group in tss_table.groupby("chrom")
}
</code></pre>
<ul>
<li>
<p>This creates a dictionary: for each chromosome, we get a <strong>sorted array</strong> of all TSSs.</p>
</li>
</ul>
<h3>Step 6: Find Closest TSS (Using Binary Search)</h3>
<pre><code class="language-python">def fast_closest_tss(chrom, center):
    if chrom not in tss_dict:
        return np.nan
    tss_array = tss_dict[chrom]
    idx = np.searchsorted(tss_array, center)
    if idx == 0:
        return tss_array[0]
    elif idx == len(tss_array):
        return tss_array[-1]
    else:
        left = tss_array[idx - 1]
        right = tss_array[idx]
        return left if abs(center - left) &lt; abs(center - right) else right
</code></pre>
<h3>Step 7: Apply Closest-TSS Function to All Peaks</h3>
<pre><code class="language-python">peaks["closest_tss"] = peaks.apply(
    lambda row: fast_closest_tss(row["chrom"], row["peak_center"]),
    axis=1
)

peaks["distance_to_tss"] = np.abs(peaks["peak_center"] - peaks["closest_tss"])
</code></pre>
<ul>
<li>
<p>Now we have a new column <code inline="">distance_to_tss</code> for each peak.</p>
</li>
</ul>
<h3>Step 8: Histogram of Distances</h3>
<pre><code class="language-python">plt.hist(peaks["distance_to_tss"], bins=100, range=(0, 600000), color='hotpink')
</code></pre>
<ul>
<li>
<p>This shows the distribution of distances. Most peaks are near a TSS, but some are far.</p>
</li>
</ul>
<hr>
<h2>✅ Task A2 – Analyze Distance vs Signal Strength</h2>
<h3>Step 1: Load Full Peak Table Again</h3>
<pre><code class="language-python">peaks_full = pd.read_csv("ATAC-seq/refined_ATAC.csv")
</code></pre>
<h3>Step 2: Average the Signal Per Peak</h3>
<pre><code class="language-python">peaks_mean = peaks_full.groupby("ImmGenATAC1219.peakID").agg({
    "Signal": "mean",
    "Summit": "first",
    "chrom": "first"
}).reset_index()
</code></pre>
<ul>
<li>
<p>Rename for clarity:</p>
</li>
</ul>
<pre><code class="language-python">peaks_mean.rename(columns={
    "Signal": "mean_signal",
    "Summit": "peak_center"
}, inplace=True)
</code></pre>
<h3>Step 3: Clean Columns and Reset Index</h3>
<pre><code class="language-python">peaks_mean_clean = peaks_mean.drop(columns=[...], errors='ignore')
peaks_mean_clean = peaks_mean_clean.reset_index(drop=True)
</code></pre>
<h3>Step 4: Merge Distance Values</h3>
<pre><code class="language-python">peaks_mean_clean = peaks_mean_clean.merge(
    peaks[["ImmGenATAC1219.peakID", "distance_to_tss"]],
    on="ImmGenATAC1219.peakID",
    how="left"
)
</code></pre>
<ul>
<li>
<p>This brings in the <code inline="">distance_to_tss</code> values from Task A1 to match with signal values.</p>
</li>
</ul>
<hr>
<h3>Step 5: Plot Regression (Signal vs Distance)</h3>
<pre><code class="language-python">sns.regplot(
    data=sampled,
    x="distance_to_tss",
    y="mean_signal",
    scatter_kws={"s": 4, "alpha": 0.3},
    line_kws={"color": "red"}
)
</code></pre>
<ul>
<li>
<p>A sharp decline is visible: the signal tends to drop as distance increases.</p>
</li>
</ul>
<h3>Step 6: Pearson Correlation</h3>
<pre><code class="language-python">from scipy.stats import pearsonr
r, p = pearsonr(filtered["distance_to_tss"], filtered["mean_signal"])
r_squared = r ** 2
</code></pre>
<p><strong>Results:</strong></p>
<pre><code>Pearson r    = -0.1381
R-squared    = 0.0191
p-value      = 0.0000
</code></pre>
<ul>
<li>
<p>The correlation is statistically significant but <strong>very weak</strong>.</p>
</li>
</ul>
<blockquote>
<p>Interpretation: The farther a peak is from a TSS, the weaker its signal <strong>on average</strong>, but the effect is tiny. Most peaks still vary a lot regardless of TSS proximity.</p>
</blockquote>
<hr>

<hr>
<h2>🎓 Final Thoughts</h2>
<ul>
<li>
<p>The method is biologically sound.</p>
</li>
<li>
<p>The correlation is real but weak: <strong>regulatory peaks are <em>not always</em> close to TSSs</strong>.</p>
</li>
<li>
<p>You now have <code inline="">distance_to_tss</code> and <code inline="">mean_signal</code> ready for other analyses!</p>
</li>
</ul></body></html>

### 📈 What Does ATAC-seq Signal Depend On?

In ATAC-seq data, **signal** reflects how accessible a region of DNA is to enzymatic cleavage and sequencing. It’s influenced by both biological and technical factors.

---

### 🔬 **Biological Factors**

1. **Chromatin Accessibility**
   - The more “open” a DNA region is (i.e., not tightly wrapped around nucleosomes), the higher the signal.
   - Promoters and enhancers are typically more accessible and therefore show stronger signals.

2. **Cell Type–Specific Regulation**
   - Some peaks are only accessible in specific cell types or conditions (e.g., activated T-cells vs. naive T-cells).

3. **Transcription Factor Binding**
   - DNA regions bound by transcription factors (TFs) often have elevated accessibility—especially if TFs recruit coactivators that open chromatin.

4. **Histone Modifications**
   - Active histone marks such as H3K27ac (enhancers) and H3K4me3 (promoters) are associated with higher ATAC-seq signals.

5. **Distance to TSS (Transcription Start Site)**
   - Promoters near TSS often show strong signal, but strong enhancers can also exist far away from the TSS.
   - In your project, this distance explains only a small part of the variability in signal.

---

### 🧪 **Technical Factors**

1. **GC Content and Mappability**
   - Regions with extreme GC content or repetitive sequences may have reduced signal due to sequencing or alignment biases.

2. **Read Depth**
   - Low sequencing depth in a given region can reduce the observed signal, even if it’s biologically active.

3. **Batch Effects / Noise**
   - Differences in library prep, sequencing batches, or data processing can introduce signal variability that’s not biologically meaningful.

---

### 🧠 Summary

> **Interpretation:** The farther a peak is from a TSS, the weaker its signal on average—but this effect is *very small*. Most peaks vary in signal due to other biological and technical factors.

