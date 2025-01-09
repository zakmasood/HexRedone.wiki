<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Connection and Logic in H3X</h1>
<p>Connections and logic systems are the core of <strong>H3X</strong>'s modular automation. The <strong><code inline="">ConnectableBuilding</code></strong> class serves as the foundation for buildings to interact and transfer resources or signals across your factory network.</p>
<hr>
<h2>🔗 <strong>Connection System Overview</strong></h2>
<p>The connection system in <strong>H3X</strong> allows buildings to:</p>
<ul>
<li><strong>Dynamically link</strong> with other buildings.</li>
<li>Share resources and signals through <strong>connection points</strong>.</li>
<li>Enable <strong>event-driven interactions</strong> for seamless automation.</li>
</ul>
<hr>
<h2>🏗️ <strong>ConnectableBuilding Class</strong></h2>
<p>The <strong><code inline="">ConnectableBuilding</code></strong> class is an abstract base class that provides the structure for buildings to establish and manage connections. It uses a dictionary of <strong>connection points</strong> to handle available connection slots and supports custom connection rules via override methods.</p>
<hr>
<h3>📋 <strong>Core Features</strong></h3>

Feature | Description
-- | --
Connection Points | Defines where other buildings can connect.
Event-Driven System | Triggers events when connections are established or removed.
Connection Validation | Ensures only compatible buildings can connect.
Dynamic Connections | Supports real-time linking and unlinking of buildings.


<hr>
<h3>🛠️ <strong>Example: Custom Connection Logic</strong></h3>
<p>The <code inline="">CanConnectTo</code> method is abstract and must be implemented in derived classes. For instance:</p>
<pre><code class="language-csharp">public class Storage : ConnectableBuilding
{
    public override bool CanConnectTo(ConnectableBuilding otherBuilding)
    {
        // Storage can only connect to buildings with compatible resource types
        return otherBuilding is Sawmill || otherBuilding is Drill;
    }
}
</code></pre>
<hr>
<h2>⚡ <strong>Event System</strong></h2>
<h3><strong>Available Events</strong></h3>
<ul>
<li><strong><code inline="">OnConnected</code></strong>: Invoked when a connection is successfully established.</li>
<li><strong><code inline="">OnDisconnected</code></strong>: Invoked when a connection is removed.</li>
</ul>
<h3><strong>Usage Example</strong></h3>
<pre><code class="language-csharp">public class CustomBuilding : ConnectableBuilding
{
    private void Start()
    {
        OnConnected += (building) =&gt; Debug.Log($"Connected to {building.name}");
        OnDisconnected += (building) =&gt; Debug.Log($"Disconnected from {building.name}");
    }
}
</code></pre>
<hr>
<h2>🧠 <strong>Logic Flow</strong></h2>
<ol>
<li>
<p><strong>Initialize Connections</strong>:</p>
<ul>
<li>At runtime, <code inline="">ConnectionPoints</code> are populated from child transforms in the prefab.</li>
</ul>
</li>
<li>
<p><strong>Validate Compatibility</strong>:</p>
<ul>
<li>The <code inline="">CanConnectTo</code> method ensures that only compatible buildings can connect.</li>
</ul>
</li>
<li>
<p><strong>Manage Resources</strong>:</p>
<ul>
<li>Buildings like the <strong>Sawmill</strong> pull resources from connected <strong>Storage</strong> units and push output back.</li>
</ul>
</li>
<li>
<p><strong>Reset Connections</strong>:</p>
<ul>
<li>The <code inline="">ResetConnectionPoints</code> method clears connection states for rebuilding layouts dynamically.</li>
</ul>
</li>
</ol>
<hr>
<h2>🌟 <strong>Best Practices</strong></h2>
<ul>
<li>Use <strong>clear prefab markers</strong> for connection points (e.g., <code inline="">CableTerminal</code> child objects).</li>
<li>Implement <strong>specific connection logic</strong> for specialized buildings by overriding <code inline="">CanConnectTo</code>.</li>
<li>Utilize <strong>events</strong> to trigger animations or effects during connection changes.</li>
</ul>
<hr>
</body></html><!--EndFragment-->
</html>