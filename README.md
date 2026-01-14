<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Student Vocabulary Speaking Slides</title>
<style>
:root {
--color-bg-base: #0f172a;
--color-bg-elevated: #020617;
--color-bg-surface: #1e293b;
--color-text-primary: #f1f5f9;
--color-text-secondary: #cbd5e1;
--color-text-accent: #38bdf8;
--color-primary: #38bdf8;
}

```
    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
    }

    body {
        font-family: Arial, sans-serif;
        background-color: var(--color-bg-elevated);
        color: var(--color-text-primary);
        padding: 20px 0;
    }

    .slide {
        width: 960px;
        height: 540px;
        margin: 0 auto 40px;
        display: flex;
        flex-direction: column;
        padding: 3rem;
        background-color: var(--color-bg-base);
        position: relative;
        overflow: hidden;
        border-radius: 12px;
        box-shadow: 0 10px 25px rgba(0,0,0,0.5);
    }

    .slide h2 {
        font-size: 2rem;
        margin-bottom: 1rem;
        color: var(--color-text-accent);
    }

    .slide-content {
        display: flex;
        gap: 2rem;
        flex: 1;
        align-items: stretch;
        min-height: 0;
    }

    .slide-image {
        flex: 0 0 50%;
        background-color: var(--color-bg-surface);
        border-radius: 8px;
        overflow: hidden;
        display: flex;
        align-items: center;
        justify-content: center;
    }

    .slide-image img {
        width: 100%;
        height: 100%;
        object-fit: cover;
    }

    .slide-text {
        flex: 1;
        display: flex;
        flex-direction: column;
        justify-content: space-between;
    }

    .word-list {
        background-color: var(--color-bg-surface);
        padding: 1.25rem;
        border-radius: 8px;
        margin-bottom: 1rem;
    }

    .word-list h3 {
        font-size: 0.9rem;
        text-transform: uppercase;
        letter-spacing: 0.05em;
        color: var(--color-text-accent);
        margin-bottom: 0.75rem;
    }

    .words {
        display: flex;
        flex-wrap: wrap;
        gap: 0.5rem;
    }

    .word-tag {
        background-color: rgba(56, 189, 248, 0.1);
        color: var(--color-text-accent);
        padding: 0.4rem 0.7rem;
        border-radius: 4px;
        font-size: 0.9rem;
        border: 1px solid rgba(56, 189, 248, 0.3);
        cursor: pointer;
        transition: all 0.2s;
    }

    .word-tag:hover {
        background-color: var(--color-primary);
        color: var(--color-bg-base);
    }

    .prompt {
        background-color: rgba(56, 189, 248, 0.05);
        padding: 1.25rem;
        border-left: 4px solid var(--color-text-accent);
        border-radius: 4px;
    }

    .prompt h3 {
        font-size: 0.9rem;
        color: var(--color-text-accent);
        margin-bottom: 0.5rem;
    }

    .prompt p {
        font-size: 1.1rem;
        line-height: 1.4;
        color: var(--color-text-secondary);
        font-style: italic;
    }

    .group-intro-slide {
        justify-content: center;
        align-items: center;
        text-align: center;
        background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
    }

    .group-intro-slide h2 {
        font-size: 3.5rem;
        margin-bottom: 1.5rem;
    }

    .group-intro-slide .word-cloud {
        font-size: 1.25rem;
        color: var(--color-text-secondary);
        max-width: 700px;
        margin-bottom: 2rem;
        line-height: 1.6;
    }

    .instruction {
        font-size: 1rem;
        color: var(--color-text-accent);
        opacity: 0.8;
    }

    .nav-info {
        position: fixed;
        bottom: 20px;
        right: 20px;
        background-color: var(--color-bg-surface);
        padding: 0.75rem 1.5rem;
        border-radius: 4px;
        font-size: 0.875rem;
        color: var(--color-text-secondary);
        box-shadow: 0 4px 6px rgba(0,0,0,0.3);
        z-index: 100;
    }
    
    .speaker-icon {
        margin-left: 5px;
        font-size: 0.8em;
    }
</style>

```

</head>
<body>

```
<div class="slide group-intro-slide">
    <h2>1. Time & Routine</h2>
    <div class="word-cloud">
        morning, wake up, now, several, when, until, while
    </div>
    <p class="instruction">Use the following 4 slides to describe photos using these words.<br>Click a word to hear it pronounced.</p>
</div>

<div class="slide">
    <h2>Daily Habits</h2>
    <div class="slide-content">
        <div class="slide-image">
            <img src="[https://images.unsplash.com/photo-1494438639946-1ebd1d20bf85?w=800&h=600&fit=crop](https://images.unsplash.com/photo-1494438639946-1ebd1d20bf85?w=800&h=600&fit=crop)" alt="morning alarm" onerror="this.src='[https://images.pexels.com/photos/1024613/pexels-photo-1024613.jpeg?w=800&h=600&fit=crop](https://images.pexels.com/photos/1024613/pexels-photo-1024613.jpeg?w=800&h=600&fit=crop)';">
        </div>
        <div class="slide-text">
            <div class="word-list">
                <h3>Target Vocabulary</h3>
                <div class="words">
                    <span class="word-tag" onclick="speak('morning')">morning</span>
                    <span class="word-tag" onclick="speak('wake up')">wake up</span>
                    <span class="word-tag" onclick="speak('now')">now</span>
                    <span class="word-tag" onclick="speak('several')">several</span>
                    <span class="word-tag" onclick="speak('when')">when</span>
                </div>
            </div>
            <div class="prompt">
                <h3>Speaking Task</h3>
                <p>"Describe the typical morning routine shown here and explain what happens when the alarm rings."</p>
            </div>
        </div>
    </div>
</div>

<div class="slide">
    <h2>Waiting for Change</h2>
    <div class="slide-content">
        <div class="slide-image">
            <img src="[https://images.unsplash.com/photo-1507034857616-20adfd10d616?w=800&h=600&fit=crop](https://images.unsplash.com/photo-1507034857616-20adfd10d616?w=800&h=600&fit=crop)" alt="waiting clock" onerror="this.src='[https://images.pexels.com/photos/595804/pexels-photo-595804.jpeg?w=800&h=600&fit=crop](https://images.pexels.com/photos/595804/pexels-photo-595804.jpeg?w=800&h=600&fit=crop)';">
        </div>
        <div class="slide-text">
            <div class="word-list">
                <h3>Target Vocabulary</h3>
                <div class="words">
                    <span class="word-tag" onclick="speak('until')">until</span>
                    <span class="word-tag" onclick="speak('while')">while</span>
                    <span class="word-tag" onclick="speak('now')">now</span>
                    <span class="word-tag" onclick="speak('several')">several</span>
                    <span class="word-tag" onclick="speak('morning')">morning</span>
                </div>
            </div>
            <div class="prompt">
                <h3>Speaking Task</h3>
                <p>"Explain what the person does while waiting and how long they must wait until the meeting starts."</p>
            </div>
        </div>
    </div>
</div>

<div class="slide">
    <h2>The Busy Hour</h2>
    <div class="slide-content">
        <div class="slide-image">
            <img src="[https://images.unsplash.com/photo-1497215728101-856f4ea42174?w=800&h=600&fit=crop](https://images.unsplash.com/photo-1497215728101-856f4ea42174?w=800&h=600&fit=crop)" alt="busy office" onerror="this.src='[https://images.pexels.com/photos/318432/pexels-photo-318432.jpeg?w=800&h=600&fit=crop](https://images.pexels.com/photos/318432/pexels-photo-318432.jpeg?w=800&h=600&fit=crop)';">
        </div>
        <div class="slide-text">
            <div class="word-list">
                <h3>Target Vocabulary</h3>
                <div class="words">
                    <span class="word-tag" onclick="speak('when')">when</span>
                    <span class="word-tag" onclick="speak('wake up')">wake up</span>
                    <span class="word-tag" onclick="speak('while')">while</span>
                    <span class="word-tag" onclick="speak('until')">until</span>
                    <span class="word-tag" onclick="speak('now')">now</span>
                </div>
            </div>
            <div class="prompt">
                <h3>Speaking Task</h3>
                <p>"Tell me about several things happening now in this office. What do they do when a client arrives?"</p>
            </div>
        </div>
    </div>
</div>

<div class="slide">
    <h2>Starting Early</h2>
    <div class="slide-content">
        <div class="slide-image">
            <img src="[https://images.unsplash.com/photo-1470252649378-9c29740c9fa8?w=800&h=600&fit=crop](https://images.unsplash.com/photo-1470252649378-9c29740c9fa8?w=800&h=600&fit=crop)" alt="sunrise coffee" onerror="this.src='[https://images.pexels.com/photos/159510/pexels-photo-159510.jpeg?w=800&h=600&fit=crop](https://images.pexels.com/photos/159510/pexels-photo-159510.jpeg?w=800&h=600&fit=crop)';">
        </div>
        <div class="slide-text">
            <div class="word-list">
                <h3>Target Vocabulary</h3>
                <div class="words">
                    <span class="word-tag" onclick="speak('several')">several</span>
                    <span class="word-tag" onclick="speak('morning')">morning</span>
                    <span class="word-tag" onclick="speak('wake up')">wake up</span>
                    <span class="word-tag" onclick="speak('until')">until</span>
                    <span class="word-tag" onclick="speak('while')">while</span>
                </div>
            </div>
            <div class="prompt">
                <h3>Speaking Task</h3>
                <p>"Compare this quiet morning to a busy one. What happens while the sun is coming up?"</p>
            </div>
        </div>
    </div>
</div>

<div class="slide group-intro-slide">
    <h2>2. Feelings & Actions</h2>
    <div class="word-cloud">
        alone, boring, waiting, happens, dream, bored, funny, nothing
    </div>
    <p class="instruction">Use the following 4 slides to describe photos using these words.<br>Click a word to hear it pronounced.</p>
</div>

<div class="slide">
    <h2>Solitude</h2>
    <div class="slide-content">
        <div class="slide-image">
            <img src="[https://images.unsplash.com/photo-1509248961158-e54f6934749c?w=800&h=600&fit=crop](https://images.unsplash.com/photo-1509248961158-e54f6934749c?w=800&h=600&fit=crop)" alt="lonely bench" onerror="this.src='[https://images.pexels.com/photos/333448/pexels-photo-333448.jpeg?w=800&h=600&fit=crop](https://images.pexels.com/photos/333448/pexels-photo-333448.jpeg?w=800&h=600&fit=crop)';">
        </div>
        <div class="slide-text">
            <div class="word-list">
                <h3>Target Vocabulary</h3>
                <div class="words">
                    <span class="word-tag" onclick="speak('alone')">alone</span>
                    <span class="word-tag" onclick="speak('boring')">boring</span>
                    <span class="word-tag" onclick="speak('waiting')">waiting</span>
                    <span class="word-tag" onclick="speak('happens')">happens</span>
                    <span class="word-tag" onclick="speak('nothing')">nothing</span>
                </div>
            </div>
            <div class="prompt">
                <h3>Speaking Task</h3>
                <p>"How does this person feel being alone? What happens if nothing changes for an hour?"</p>
            </div>
        </div>
    </div>
</div>

<div class="slide">
    <h2>The Long Afternoon</h2>
    <div class="slide-content">
        <div class="slide-image">
            <img src="[https://images.unsplash.com/photo-1516339901600-2e1a6298ed74?w=800&h=600&fit=crop](https://images.unsplash.com/photo-1516339901600-2e1a6298ed74?w=800&h=600&fit=crop)" alt="bored person" onerror="this.src='[https://images.pexels.com/photos/3760263/pexels-photo-3760263.jpeg?w=800&h=600&fit=crop](https://images.pexels.com/photos/3760263/pexels-photo-3760263.jpeg?w=800&h=600&fit=crop)';">
        </div>
        <div class="slide-text">
            <div class="word-list">
                <h3>Target Vocabulary</h3>
                <div class="words">
                    <span class="word-tag" onclick="speak('dream')">dream</span>
                    <span class="word-tag" onclick="speak('bored')">bored</span>
                    <span class="word-tag" onclick="speak('funny')">funny</span>
                    <span class="word-tag" onclick="speak('alone')">alone</span>
                    <span class="word-tag" onclick="speak('waiting')">waiting</span>
                </div>
            </div>
            <div class="prompt">
                <h3>Speaking Task</h3>
                <p>"This student looks bored. Do you think they are having a dream about something funny?"</p>
            </div>
        </div>
    </div>
</div>

<div class="slide">
    <h2>Surprise Moments</h2>
    <div class="slide-content">
        <div class="slide-image">
            <img src="[https://images.unsplash.com/photo-1527224857830-43a7acc85260?w=800&h=600&fit=crop](https://images.unsplash.com/photo-1527224857830-43a7acc85260?w=800&h=600&fit=crop)" alt="funny joke" onerror="this.src='[https://images.pexels.com/photos/1587014/pexels-photo-1587014.jpeg?w=800&h=600&fit=crop](https://images.pexels.com/photos/1587014/pexels-photo-1587014.jpeg?w=800&h=600&fit=crop)';">
        </div>
        <div class="slide-text">
            <div class="word-list">
                <h3>Target Vocabulary</h3>
                <div class="words">
                    <span class="word-tag" onclick="speak('boring')">boring</span>
                    <span class="word-tag" onclick="speak('bored')">bored</span>
                    <span class="word-tag" onclick="speak('nothing')">nothing</span>
                    <span class="word-tag" onclick="speak('happens')">happens</span>
                    <span class="word-tag" onclick="speak('funny')">funny</span>
                </div>
            </div>
            <div class="prompt">
                <h3>Speaking Task</h3>
                <p>"Describe a funny situation. What happens to make a boring day better?"</p>
            </div>
        </div>
    </div>
</div>

<div class="slide">
    <h2>Deep Sleep</h2>
    <div class="slide-content">
        <div class="slide-image">
            <img src="[https://images.unsplash.com/photo-1511295742364-911917188c03?w=800&h=600&fit=crop](https://images.unsplash.com/photo-1511295742364-911917188c03?w=800&h=600&fit=crop)" alt="dreaming sleep" onerror="this.src='[https://images.pexels.com/photos/3771069/pexels-photo-3771069.jpeg?w=800&h=600&fit=crop](https://images.pexels.com/photos/3771069/pexels-photo-3771069.jpeg?w=800&h=600&fit=crop)';">
        </div>
        <div class="slide-text">
            <div class="word-list">
                <h3>Target Vocabulary</h3>
                <div class="words">
                    <span class="word-tag" onclick="speak('waiting')">waiting</span>
                    <span class="word-tag" onclick="speak('dream')">dream</span>
                    <span class="word-tag" onclick="speak('alone')">alone</span>
                    <span class="word-tag" onclick="speak('nothing')">nothing</span>
                    <span class="word-tag" onclick="speak('happens')">happens</span>
                </div>
            </div>
            <div class="prompt">
                <h3>Speaking Task</h3>
                <p>"Is the person waiting for something or just having a dream? Tell me what happens in the dream."</p>
            </div>
        </div>
    </div>
</div>

<div class="slide group-intro-slide">
    <h2>3. Safety & Business</h2>
    <div class="word-cloud">
        reliable, insurance, safe, learn, poor, meeting, last
    </div>
    <p class="instruction">Use the following 4 slides to describe photos using these words.<br>Click a word to hear it pronounced.</p>
</div>

<div class="slide">
    <h2>Trust</h2>
    <div class="slide-content">
        <div class="slide-image">
            <img src="[https://images.unsplash.com/photo-1521791136064-7986c2920216?w=800&h=600&fit=crop](https://images.unsplash.com/photo-1521791136064-7986c2920216?w=800&h=600&fit=crop)" alt="handshake business" onerror="this.src='[https://images.pexels.com/photos/3184418/pexels-photo-3184418.jpeg?w=800&h=600&fit=crop](https://images.pexels.com/photos/3184418/pexels-photo-3184418.jpeg?w=800&h=600&fit=crop)';">
        </div>
        <div class="slide-text">
            <div class="word-list">
                <h3>Target Vocabulary</h3>
                <div class="words">
                    <span class="word-tag" onclick="speak('reliable')">reliable</span>
                    <span class="word-tag" onclick="speak('insurance')">insurance</span>
                    <span class="word-tag" onclick="speak('safe')">safe</span>
                    <span class="word-tag" onclick="speak('learn')">learn</span>
                    <span class="word-tag" onclick="speak('poor')">poor</span>
                </div>
            </div>
            <div class="prompt">
                <h3>Speaking Task</h3>
                <p>"Why is it important to have a reliable partner in business? How do they stay safe from poor decisions?"</p>
            </div>
        </div>
    </div>
</div>

<div class="slide">
    <h2>Corporate Strategy</h2>
    <div class="slide-content">
        <div class="slide-image">
            <img src="[https://images.unsplash.com/photo-1542744173-8e7e53415bb0?w=800&h=600&fit=crop](https://images.unsplash.com/photo-1542744173-8e7e53415bb0?w=800&h=600&fit=crop)" alt="office meeting" onerror="this.src='[https://images.pexels.com/photos/3184291/pexels-photo-3184291.jpeg?w=800&h=600&fit=crop](https://images.pexels.com/photos/3184291/pexels-photo-3184291.jpeg?w=800&h=600&fit=crop)';">
        </div>
        <div class="slide-text">
            <div class="word-list">
                <h3>Target Vocabulary</h3>
                <div class="words">
                    <span class="word-tag" onclick="speak('meeting')">meeting</span>
                    <span class="word-tag" onclick="speak('last')">last</span>
                    <span class="word-tag" onclick="speak('reliable')">reliable</span>
                    <span class="word-tag" onclick="speak('safe')">safe</span>
                    <span class="word-tag" onclick="speak('learn')">learn</span>
                </div>
            </div>
            <div class="prompt">
                <h3>Speaking Task</h3>
                <p>"Describe the last meeting you attended. What did you learn during the discussion?"</p>
            </div>
        </div>
    </div>
</div>

<div class="slide">
    <h2>Protection</h2>
    <div class="slide-content">
        <div class="slide-image">
            <img src="[https://images.unsplash.com/photo-1512418490979-92798ccc1380?w=800&h=600&fit=crop](https://images.unsplash.com/photo-1512418490979-92798ccc1380?w=800&h=600&fit=crop)" alt="padlock security" onerror="this.src='[https://images.pexels.com/photos/279813/pexels-photo-279813.jpeg?w=800&h=600&fit=crop](https://images.pexels.com/photos/279813/pexels-photo-279813.jpeg?w=800&h=600&fit=crop)';">
        </div>
        <div class="slide-text">
            <div class="word-list">
                <h3>Target Vocabulary</h3>
                <div class="words">
                    <span class="word-tag" onclick="speak('insurance')">insurance</span>
                    <span class="word-tag" onclick="speak('poor')">poor</span>
                    <span class="word-tag" onclick="speak('meeting')">meeting</span>
                    <span class="word-tag" onclick="speak('last')">last</span>
                    <span class="word-tag" onclick="speak('reliable')">reliable</span>
                </div>
            </div>
            <div class="prompt">
                <h3>Speaking Task</h3>
                <p>"Explain how insurance keeps people safe from poor luck. How long does the protection last?"</p>
            </div>
        </div>
    </div>
</div>

<div class="slide">
    <h2>Education</h2>
    <div class="slide-content">
        <div class="slide-image">
            <img src="[https://images.unsplash.com/photo-1434030216411-0b793f4b4173?w=800&h=600&fit=crop](https://images.unsplash.com/photo-1434030216411-0b793f4b4173?w=800&h=600&fit=crop)" alt="student study" onerror="this.src='[https://images.pexels.com/photos/301920/pexels-photo-301920.jpeg?w=800&h=600&fit=crop](https://images.pexels.com/photos/301920/pexels-photo-301920.jpeg?w=800&h=600&fit=crop)';">
        </div>
        <div class="slide-text">
            <div class="word-list">
                <h3>Target Vocabulary</h3>
                <div class="words">
                    <span class="word-tag" onclick="speak('safe')">safe</span>
                    <span class="word-tag" onclick="speak('learn')">learn</span>
                    <span class="word-tag" onclick="speak('meeting')">meeting</span>
                    <span class="word-tag" onclick="speak('last')">last</span>
                    <span class="word-tag" onclick="speak('insurance')">insurance</span>
                </div>
            </div>
            <div class="prompt">
                <h3>Speaking Task</h3>
                <p>"What is the best way to learn a new skill? Do you feel safe when you have reliable information?"</p>
            </div>
        </div>
    </div>
</div>

<div class="slide group-intro-slide">
    <h2>4. Nature & Travel</h2>
    <div class="word-cloud">
        sea, wardrobe, rather, weather, wind, degrees, between, holiday
    </div>
    <p class="instruction">Use the following 4 slides to describe photos using these words.<br>Click a word to hear it pronounced.</p>
</div>

<div class="slide">
    <h2>The Coast</h2>
    <div class="slide-content">
        <div class="slide-image">
            <img src="[https://images.unsplash.com/photo-1505118380757-91f5f45d8de4?w=800&h=600&fit=crop](https://images.unsplash.com/photo-1505118380757-91f5f45d8de4?w=800&h=600&fit=crop)" alt="sea ocean" onerror="this.src='[https://images.pexels.com/photos/1001633/pexels-photo-1001633.jpeg?w=800&h=600&fit=crop](https://images.pexels.com/photos/1001633/pexels-photo-1001633.jpeg?w=800&h=600&fit=crop)';">
        </div>
        <div class="slide-text">
            <div class="word-list">
                <h3>Target Vocabulary</h3>
                <div class="words">
                    <span class="word-tag" onclick="speak('sea')">sea</span>
                    <span class="word-tag" onclick="speak('wardrobe')">wardrobe</span>
                    <span class="word-tag" onclick="speak('rather')">rather</span>
                    <span class="word-tag" onclick="speak('weather')">weather</span>
                    <span class="word-tag" onclick="speak('wind')">wind</span>
                </div>
            </div>
            <div class="prompt">
                <h3>Speaking Task</h3>
                <p>"Describe the weather at the sea. Would you rather stay inside or go out in the wind?"</p>
            </div>
        </div>
    </div>
</div>

<div class="slide">
    <h2>Temperature</h2>
    <div class="slide-content">
        <div class="slide-image">
            <img src="[https://images.unsplash.com/photo-1473496169904-658ba7c44d8a?w=800&h=600&fit=crop](https://images.unsplash.com/photo-1473496169904-658ba7c44d8a?w=800&h=600&fit=crop)" alt="thermometer weather" onerror="this.src='[https://images.pexels.com/photos/209831/pexels-photo-209831.jpeg?w=800&h=600&fit=crop](https://images.pexels.com/photos/209831/pexels-photo-209831.jpeg?w=800&h=600&fit=crop)';">
        </div>
        <div class="slide-text">
            <div class="word-list">
                <h3>Target Vocabulary</h3>
                <div class="words">
                    <span class="word-tag" onclick="speak('degrees')">degrees</span>
                    <span class="word-tag" onclick="speak('between')">between</span>
                    <span class="word-tag" onclick="speak('holiday')">holiday</span>
                    <span class="word-tag" onclick="speak('sea')">sea</span>
                    <span class="word-tag" onclick="speak('weather')">weather</span>
                </div>
            </div>
            <div class="prompt">
                <h3>Speaking Task</h3>
                <p>"The temperature is between 20 and 30 degrees. Is this perfect weather for a holiday?"</p>
            </div>
        </div>
    </div>
</div>

<div class="slide">
    <h2>Stormy Days</h2>
    <div class="slide-content">
        <div class="slide-image">
            <img src="[https://images.unsplash.com/photo-1527482797697-8795b05a13fe?w=800&h=600&fit=crop](https://images.unsplash.com/photo-1527482797697-8795b05a13fe?w=800&h=600&fit=crop)" alt="stormy trees" onerror="this.src='[https://images.pexels.com/photos/1446076/pexels-photo-1446076.jpeg?w=800&h=600&fit=crop](https://images.pexels.com/photos/1446076/pexels-photo-1446076.jpeg?w=800&h=600&fit=crop)';">
        </div>
        <div class="slide-text">
            <div class="word-list">
                <h3>Target Vocabulary</h3>
                <div class="words">
                    <span class="word-tag" onclick="speak('wardrobe')">wardrobe</span>
                    <span class="word-tag" onclick="speak('rather')">rather</span>
                    <span class="word-tag" onclick="speak('wind')">wind</span>
                    <span class="word-tag" onclick="speak('degrees')">degrees</span>
                    <span class="word-tag" onclick="speak('holiday')">holiday</span>
                </div>
            </div>
            <div class="prompt">
                <h3>Speaking Task</h3>
                <p>"Look at the wind in the trees. What clothes should you pick from your wardrobe today?"</p>
            </div>
        </div>
    </div>
</div>

<div class="slide">
    <h2>Travel Preparation</h2>
    <div class="slide-content">
        <div class="slide-image">
            <img src="[https://images.unsplash.com/photo-1527633593644-3d1a19ee9f94?w=800&h=600&fit=crop](https://images.unsplash.com/photo-1527633593644-3d1a19ee9f94?w=800&h=600&fit=crop)" alt="airport suitcase" onerror="this.src='[https://images.pexels.com/photos/1008155/pexels-photo-1008155.jpeg?w=800&h=600&fit=crop](https://images.pexels.com/photos/1008155/pexels-photo-1008155.jpeg?w=800&h=600&fit=crop)';">
        </div>
        <div class="slide-text">
            <div class="word-list">
                <h3>Target Vocabulary</h3>
                <div class="words">
                    <span class="word-tag" onclick="speak('between')">between</span>
                    <span class="word-tag" onclick="speak('sea')">sea</span>
                    <span class="word-tag" onclick="speak('weather')">weather</span>
                    <span class="word-tag" onclick="speak('wind')">wind</span>
                    <span class="word-tag" onclick="speak('rather')">rather</span>
                </div>
            </div>
            <div class="prompt">
                <h3>Speaking Task</h3>
                <p>"Would you rather fly to the sea or to the mountains? Tell me about your dream holiday."</p>
            </div>
        </div>
    </div>
</div>

<div class="nav-info">Scroll down to view all slides • Click tags for audio</div>

<script>
    function speak(text) {
        if ('speechSynthesis' in window) {
            const utterance = new SpeechSynthesisUtterance(text);
            utterance.lang = 'en-US';
            utterance.rate = 0.9;
            window.speechSynthesis.speak(utterance);
        }
    }
</script>

```

</body>
</html>
