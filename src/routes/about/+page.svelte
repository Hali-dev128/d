<article>
    <section class="about card">
        <h2 class="text-xl font-bold mb-1.5">Our Mission</h2>
        <p>We believe relationships built on faith are relationships built to last. Our mission is to connect Christians with one another and with people who respect Christian values, fostering authentic, God-centered relationships.</p>
    </section>

    <section class="val">
        <h2 class="text-xl font-bold mb-1.5">Core Values</h2>
        <ul>
            <li class="card">Faith at the center</li>
            <li class="card">Respect and inclusivity</li>
            <li class="card">Safety first</li>
        </ul>
    </section>
    
    <section class="why">
        <h2 class="text-xl font-bold mb-1.5">Why Us?</h2>
        <ul>
            <li class="card">Meaningful connections</li>
            <li class="card">Built for believers, open to all</li>
            <li class="card">Christian-first matchmaking</li>
            <li class="card">Prayer groups, Bible studies, and community events</li>
        </ul>
    </section>
</article>

<style>
    .about, .val, .why {
        width: var(--width);
        margin: 0 auto;
        padding: 20px;
    }
    .val, .why {padding: 0;}

    article {
        margin-top: var(--gap);
        display: grid;
        grid-gap: var(--gap);
    }

    ul {
        display: flex;
        gap: 10px;
        flex-wrap: wrap;
    }

    li {
        padding: 15px;
    }
</style>