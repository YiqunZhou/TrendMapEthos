<script>
    // --- Asset URLs ---
    const LOGO_URL = "https://res.cloudinary.com/dufnjfidt/image/upload/v1765253170/EthosTrendMap_iqvbyq.png";

    const TREND_CARD_VISUAL_URL = "https://res.cloudinary.com/dufnjfidt/image/upload/v1765255474/sustainable_materials_1024x_jusiwd.webp";
    const BACKGROUND_IMAGES = {
        Technology: "https://res.cloudinary.com/dufnjfidt/image/upload/v1765258498/TECH_o5ews6.png",
        Policy: "https://res.cloudinary.com/dufnjfidt/image/upload/v1765258499/POLICY_au3l3i.png",
        Social: "https://res.cloudinary.com/dufnjfidt/image/upload/v1765258500/SOCIAL_cthkby.png",
        Market: "https://res.cloudinary.com/dufnjfidt/image/upload/v1765258497/MARKET_wsdyli.png",
        'Consumer Product': "https://res.cloudinary.com/dufnjfidt/image/upload/v1765258496/CONSUMER_pjb8za.png",
    };

    // --- State and Handlers ---
    let selectedIndustry = 'All'; // 'All' shows all dots, otherwise filters by name
    let activeDotCard = null; // { industry: 'Fashion', x: 150, y: 150, trend: 'New Sustainable!' }
    let activeTrendCard = null; // Used for the square card popup

    const handleIndustryClick = (industry) => {
        // Toggle the selection: if the same one is clicked, show 'All'
        selectedIndustry = selectedIndustry === industry ? 'All' : industry;
    };

    const handleDotClick = (event, dotData) => {
        // Stop event propagation to prevent the outer click handler from closing the card immediately
        event.stopPropagation();
        
        // Calculate the position relative to the main map container for positioning the card
        const mapRect = event.currentTarget.closest('.trend-map-container').getBoundingClientRect();
        
        activeDotCard = {
            ...dotData,
            // Use clientX/Y and subtract map's top/left to get coordinates relative to the map
            x: event.clientX - mapRect.left, 
            y: event.clientY - mapRect.top,
        };
    };

    const handleSquareClick = (event, trendData) => {
        event.stopPropagation();
        activeTrendCard = trendData;
    }

    const closeAllCards = () => {
        activeDotCard = null;
        activeTrendCard = null;
    };

    // --- Mock Data ---

    const industries = [
        { name: 'Fashion', color: '#E91E63' }, // Pink
        { name: 'Footwear', color: '#4CAF50' }, // Green
        { name: 'Interior Design', color: '#2196F3' }, // Blue
        { name: 'Consumer Goods', color: '#FFEB3B' }, // Yellow
        { name: 'Electronics', color: '#9C27B0' }, // Purple
        { name: 'Packaging', color: '#FF9800' }, // Orange
    ];

    const keywords = [
        'Recycled Polyester', 'Mass Timber', 'Post-Consumer Waste', 
        'Traceability', 'Recycled Polyester', 'Mass Timber', 
        'Post-Consumer Waste', 'Traceability'
    ];

    // Placeholder trend dots data
    const trendDots = [
        // Fashion - Pink
        { industry: 'Fashion', stage: 'NOW', color: '#E91E63', trend: 'New Sustainable!', top: '40%', left: '48%', size: '30px' },
        { industry: 'Fashion', stage: 'EMERGING', color: '#E91E63', trend: 'Circular Economy', top: '20%', left: '60%', size: '20px' },
        // Footwear - Green
        { industry: 'Footwear', stage: 'EMERGING', color: '#4CAF50', trend: 'Bio-based Materials', top: '50%', left: '30%', size: '35px' },
        { industry: 'Footwear', stage: 'FUTURE', color: '#4CAF50', trend: '3D Printing', top: '15%', left: '35%', size: '15px' },
        // Interior Design - Blue
        { industry: 'Interior Design', stage: 'NOW', color: '#2196F3', trend: 'Smart Homes', top: '65%', left: '40%', size: '40px' },
        // Consumer Goods - Yellow
        { industry: 'Consumer Goods', stage: 'EMERGING', color: '#FFEB3B', trend: 'Local Sourcing', top: '45%', left: '55%', size: '25px' },
        // Electronics - Purple
        { industry: 'Electronics', stage: 'FUTURE', color: '#9C27B0', trend: 'AI Integration', top: '75%', left: '65%', size: '20px' },
        // Packaging - Orange
        { industry: 'Packaging', stage: 'FUTURE', color: '#FF9800', trend: 'Edible Packaging', top: '30%', left: '70%', size: '30px' },
    ];

    // Placeholder data for the small square cards (right column)
    const trendSquares = [
        { trend: 'Trend 1', color: '#E91E63' },
        { trend: 'Trend 2', color: '#4CAF50' },
        { trend: 'Trend 3', color: '#2196F3' },
        { trend: 'Trend 4', color: '#FFEB3B' },
        { trend: 'Trend 5', color: '#9C27B0' },
        { trend: 'Trend 6', color: '#FF9800' },
        { trend: 'Trend 7', color: '#E91E63' },
        { trend: 'Trend 8', color: '#4CAF50' },
        { trend: 'Trend 9', color: '#2196F3' },
        { trend: 'Trend 10', color: '#FFEB3B' },
        { trend: 'Trend 11', color: '#9C27B0' },
        { trend: 'Trend 12', color: '#FF9800' },
        { trend: 'Trend 13', color: '#E91E63' },
        { trend: 'Trend 14', color: '#4CAF50' },
        { trend: 'Trend 15', color: '#2196F3' },
    ];

    // Helper function to filter dots
    $: filteredDots = selectedIndustry === 'All'
        ? trendDots
        : trendDots.filter(dot => dot.industry === selectedIndustry);

</script>

<div class="page-container" on:click={closeAllCards}>

    <div class="main-content-area">
        
        <div class="sidebar">
            <img src={LOGO_URL} alt="Ethos Logo" class="logo" />

            <section class="section">
                <h3>Industry</h3>
                <ul class="industry-list">
                    {#each industries as industry}
                        <li 
                            on:click|stopPropagation={() => handleIndustryClick(industry.name)}
                            class:selected={selectedIndustry === industry.name}
                        >
                            <span class="color-dot" style="background-color: {industry.color};"></span>
                            {industry.name}
                        </li>
                    {/each}
                </ul>
            </section>

            <section class="section">
                <h3>Weekly Keyword</h3>
                <ul class="keyword-list">
                    {#each keywords as keyword}
                        <li>{keyword}</li>
                    {/each}
                </ul>
            </section>
        </div>

        <div class="trend-map-container">
            <div class="map-bg">
                <!-- <img src="/TrendMap.jpg" alt="Map Background" class="map-overlay-image" /> -->

                {#each Object.entries(BACKGROUND_IMAGES) as [areaName, imageUrl]}
                    <div class="trend-area {areaName.toLowerCase().replace(' ', '-')}" 
                         style="background-image: url('{imageUrl}');"
                    >
                        <span class="area-text">{areaName}</span>
                    </div>
                {/each}

                <div class="circles-group">
                    <div class="circle future">FUTURE</div>
                    <div class="circle emerging">EMERGING</div>
                    <div class="circle now">NOW</div>
                </div>

                {#each filteredDots as dot (dot.trend)}
                    <div
                        class="trend-dot"
                        style="
                            background-color: {dot.color};
                            top: {dot.top};
                            left: {dot.left};
                            width: {dot.size};
                            height: {dot.size};
                            opacity: 1; /* Svelte handles the visibility via filteredDots */
                        "
                        on:click={(e) => handleDotClick(e, dot)}
                    ></div>
                {/each}
            </div>
            
            {#if activeDotCard}
                <div 
                    class="dot-popup-card"
                    style="
                        top: {activeDotCard.y}px;
                        left: {activeDotCard.x}px;
                        --card-bg-color: {activeDotCard.color};
                    "
                    on:click|stopPropagation
                >
                    <div class="card-inner">
                        <div class="card-header" style="background-color: {activeDotCard.color};">
                            <img src={TREND_CARD_VISUAL_URL} alt="Trend Visuals" class="card-visuals">
                        </div>
                        <h4>{activeDotCard.trend}</h4>
                        <p>Trend ID: 123456</p>
                        <p>Industry: {activeDotCard.industry}</p>
                        <p>Stage: {activeDotCard.stage}</p>
                        <div class="card-footer">
                            <button>View</button>
                            <button>Save</button>
                        </div>
                    </div>
                    <div class="card-tab" style="background-color: {activeDotCard.color};"></div>
                </div>
            {/if}
        </div>

        <div class="trend-squares-column">
            <div class="rolling-track">
                {#each trendSquares as square}
                    <div 
                        class="trend-square" 
                        style="background-color: {square.color};"
                        on:click={(e) => handleSquareClick(e, square)}
                        on:click|stopPropagation
                    >
                    </div>
                {/each}
            </div>
        </div>
    </div>
    
    {#if activeTrendCard}
        <div class="full-screen-overlay" on:click={closeAllCards}>
            <div class="center-trend-card" on:click|stopPropagation>
                <h2>Trend Detail: {activeTrendCard.trend}</h2>
                <p>This is the detailed view for the trend you clicked from the rolling squares.</p>
                <p>Color: {activeTrendCard.color}</p>
                <button on:click={closeAllCards}>Close</button>
            </div>
        </div>
    {/if}
</div>

<style>
    /* Reset and Main Layout */
    .page-container {
        display: flex;
        justify-content: center;
        align-items: center;
        min-height: 100vh;
        background-color: #E0E0E0; /* Light grey background */
        font-family: Arial, sans-serif;
        position: relative;
    }

    .main-content-area {
        display: flex;
        background-color: #424242; /* Dark grey interior screen */
        width: 1200px;
        height: 700px;
        padding: 30px;
        box-shadow: 0 4px 20px rgba(0, 0, 0, 0.5);
        position: relative; /* For absolutely positioned elements like the large trend card */
    }

    /* Sidebar Styles (Left Panel) */
    .sidebar {
        width: 250px;
        color: #BDBDBD;
        padding-right: 30px;
        position: relative;
        z-index: 10;
    }

    .logo {
        height: 30px;
        margin-bottom: 20px;
    }

    .section h3 {
        color: white;
        text-transform: uppercase;
        font-size: 14px;
        margin-bottom: 10px;
    }

    .industry-list, .keyword-list {
        list-style: none;
        padding: 0;
        margin-bottom: 30px;
    }

    .industry-list li {
        display: flex;
        align-items: center;
        margin: 5px 0;
        cursor: pointer;
        transition: color 0.2s;
    }

    .industry-list li:hover, .industry-list li.selected {
        color: white;
        font-weight: bold;
    }

    .color-dot {
        width: 10px;
        height: 10px;
        border-radius: 50%;
        margin-right: 8px;
        border: 1px solid #757575;
    }

    /* Trend Map Styles (Middle Section) */
    .trend-map-container {
        flex-grow: 1;
        position: relative; /* Crucial for positioning dots and popup card */
        overflow: hidden;
    }

    .map-bg {
        width: 100%;
        height: 100%;
        position: relative;
    }

    .map-overlay-image {
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        opacity: 0.1; /* For a subtle background map effect */
    }
    
    /* Trend Area Overlays (Invisible, but visually represented by background images) */
    .trend-area {
        position: absolute;
        /* Placeholder positioning based on the visual design - adjust as needed */
        background-size: cover;
        background-blend-mode: multiply;
        opacity: 0.6;
        color: white;
        display: flex;
        justify-content: center;
        align-items: center;
        font-weight: bold;
        font-size: 16px;
        text-transform: uppercase;
    }

    .area-text {
        text-shadow: 0 0 5px black;
        opacity: 0.8;
    }

    .technology { top: 5%; left: 8%; width: 40%; height: 40%; }
    .policy { top: 5%; right: 15%; width: 40%; height: 20%; }
    .social { bottom: 25%; left: 0; width: 35%; height: 35%; }
    .market { bottom: 35%; right: 5%; width: 30%; height: 40%; }
    .consumer-product { bottom:10%; left: 30%; width: 40%; height: 30%; }

    /* Circles */
    /* --- UPDATED CSS for Circles --- */

/* Circles Group remains the same */
.circles-group {
        position: absolute;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        display: flex;
        justify-content: center;
        align-items: center;
    }

.circle {
    position: absolute;
    border-radius: 50%;
    border: 1px solid #BDBDBD;
    
    /* *** KEY FIX: Position text at the top and add padding *** */
    display: flex; 
    justify-content: center; /* Keep text centered horizontally */
    align-items: flex-start; /* PUSHES CONTENT TO THE TOP */
    
    color: #BDBDBD;
    font-weight: bold;
    /* padding-top: 50px;
    padding-left:50px; Adjust this value to set the distance from the top edge */
}

    .future { width: 600px; height: 600px; font-size: 14px; }
    .emerging { width: 450px; height: 450px; font-size: 14px; }
    .now { width: 300px; height: 300px; font-size: 14px; }

    /* Trend Dots */
    .trend-dot {
        position: absolute;
        border-radius: 50%;
        cursor: pointer;
        z-index: 20; /* Above circles */
        transition: transform 0.2s, opacity 0.3s;
        box-shadow: 0 0 5px rgba(0, 0, 0, 0.5);
    }
    
    /* Dot Popup Card (Right of Dot) */
    .dot-popup-card {
        position: absolute;
        width: 250px;
        background-color: white;
        color: #424242;
        border-radius: 8px;
        box-shadow: 0 5px 15px rgba(0, 0, 0, 0.4);
        transform: translate(20px, -50%); /* Offset from click position */
        z-index: 50;
        overflow: hidden;
        /* The CSS variables for dynamic color */
        --card-bg-color: #E91E63; 
    }

    .card-inner {
        padding: 10px;
    }

    .card-header {
        height: 80px;
        margin: -10px -10px 10px -10px;
        background-color: var(--card-bg-color);
        overflow: hidden;
    }

    .card-visuals {
        width: 100%;
        height: 100%;
        object-fit: cover;
        opacity: 0.8;
    }

    .card-tab {
        position: absolute;
        width: 20px;
        height: 100%;
        top: 0;
        right: 0;
        background-color: var(--card-bg-color);
        clip-path: polygon(0% 0%, 100% 50%, 0% 100%); /* Creates a triangle pointing right */
        transform: translateX(100%); /* Moves the triangle outside the card */
    }

    .card-footer button {
        background: #F0F0F0;
        border: none;
        padding: 5px 10px;
        margin-right: 5px;
        cursor: pointer;
        border-radius: 4px;
        font-size: 12px;
    }
    
    /* Trend Squares Column (Right) */
    .trend-squares-column {
        width: 50px;
        height: 100%;
        overflow: hidden; /* Crucial for the rolling animation */
        margin-left: 20px;
        position: relative;
    }

    .rolling-track {
        display: flex;
        flex-direction: column;
        animation: roll 15s linear infinite; /* Animation applied here */
    }

    .trend-square {
        width: 40px;
        height: 40px;
        margin: 5px 0;
        border-radius: 4px;
        cursor: pointer;
        flex-shrink: 0; /* Prevents squares from shrinking */
    }

    /* Keyframe for the rolling animation */
    @keyframes roll {
        0% { transform: translateY(0%); }
        100% { transform: translateY(-50%); } /* Move half the track length up */
    }
    
    /* Full Screen Overlay and Center Card (Square Click) */
    .full-screen-overlay {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0, 0, 0, 0.7);
        display: flex;
        justify-content: center;
        align-items: center;
        z-index: 100;
    }

    .center-trend-card {
        background-color: white;
        padding: 40px;
        border-radius: 10px;
        width: 500px;
        box-shadow: 0 10px 25px rgba(0, 0, 0, 0.8);
        color: #424242;
    }
</style>