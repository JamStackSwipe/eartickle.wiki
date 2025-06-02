<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🎁 Ear Tickle Economy Overview</h1>
<h2>📊 Core Concepts</h2>
<p>Tickles are a universal, platform-wide currency that can be:</p>
<ul>
<li>
<p><strong>Purchased</strong> via Stripe</p>
</li>
<li>
<p><strong>Received</strong> as gifts from users or fans</p>
</li>
<li>
<p><strong>Spent</strong> on platform features like artist promotion or gifting</p>
</li>
<li>
<p><strong>Re-gifted</strong> to others</p>
</li>
</ul>
<p>They enable a fair and transparent creator economy, allowing both artists and fans to participate in discovery and growth.</p>
<hr>
<h2>🔄 Sources of Tickles</h2>

Source | Description | Destination Field
-- | -- | --
Stripe Purchase | User buys tickles via Stripe checkout | tickle_balance
Fan Gift | Another user sends a tickle via song card | tickle_balance


<hr>
<h2>🛡 Accounting Logic</h2>
<pre><code class="language-sql">-- tickle_balance = purchased + received - gifted - spent
</code></pre>
<p>Triggers ensure:</p>
<ul>
<li>
<p>Purchases increase balance</p>
</li>
<li>
<p>Gifting subtracts from sender, adds to receiver</p>
</li>
<li>
<p>Spending deducts from balance</p>
</li>
</ul>
<hr>
<h2>🚀 Future Features</h2>
<ul>
<li>
<p>Re-gifting directly from received tickles</p>
</li>
<li>
<p>Artist-to-artist collaboration boosts</p>
</li>
<li>
<p>Unlockable content, merch, or licenses via Tickles</p>
</li>
<li>
<p>Featured song placement costs</p>
</li>
</ul>
<hr>
<p>This document should be synced to the README and Wiki under <code inline="">docs/tickle-economy.md</code> for future contributors.</p></body></html><!--EndFragment-->
</body>
</html>