<script>
  import { onMount } from "svelte";
  import SiteShell from "#lib/components/SiteShell.svelte";
  import Outages from "#lib/components/Outages.svelte";
  import MapAndSparklines from "#lib/components/MapAndSparklines.svelte";
  import HeroChart from "#lib/components/HeroChart.svelte";
  const title = "MTA Accessibility";
  onMount(() => {
    const script = document.createElement("script");
    script.src = "https://datawrapper.dwcdn.net/9oGDF/embed.js";
    script.defer = true;
    script.dataset.target = "#datawrapper-vis-9oGDF";
    document.head.appendChild(script);
  });
</script>

<svelte:head>
  <title>{title} | NJ Smith</title>
</svelte:head>
<SiteShell {title}>
  <div class="mta">
    <h1 style="text-align: left;line-height:2rem">
      Assessing MTA Accessibility
    </h1>

    <p>
      <strong class="intro-emphasis">My dad's in a wheelchair.</strong>
      If he were ever to visit me in Brooklyn, we'd have to find ways to get around.
      This led me to get into the weeds about how often someone needing ADA equipment
      can actually utilize it, when they get to their subway stop.
    </p>
    <p>
      The good news is that Brooklyn's ADA platforms are arguably the most
      reliably accessible, and come closest to 100% operability on average over
      the last 7 years.
    </p>
    <HeroChart />

    <p>
      Upfront, some clarifying definitions: the MTA has different datasets
      measuring platform availability and equipment operability. Platform
      availability is defined as <a
        href="https://data.ny.gov/api/views/thh2-syn7/files/27c063c5-0ea9-4ad1-9a15-e2b2eb3f27c8?download=true&filename=MTA_SubwayAccessibleStationPlatformAvailability_Overview.pdf"
        target="_blank"
      >
        "the percentage of time during each month that the average platform at
        accessible stations is available to passengers who need step-free
        access."
      </a>

      Made available separately is the data on each and every elevator and
      escalator within the MTA system. Elevator and escalator availability is
      defined as
      <a
        href="https://data.ny.gov/api/views/rc78-7x78/files/440362af-c86b-4a74-b402-b9ef2a1c8862?download=true&filename=MTA_SubwayElevatorAndEscalatorAvailability_Overview.pdf"
        target="_blank"
      >
        "the percentage of time that elevators or escalators are operational."
      </a>
    </p>

    <p>
      However, there's split opinion on these figures. Proportionally, all
      boroughs do perform consistently above 90% platform availability, with an
      upward trend since around 2020. This is promising, sure, but many still
      <a
        href="https://www.newschoolfreepress.com/2024/04/15/the-new-york-city-subway-remains-largely-inaccessible-to-the-disabled-community/"
        target="_blank"
      >
        complain
      </a>
      that there's still gains to be made for disabled riders. 90% reliability systemwide
      can <i>seem</i> good, it does also suggest a one-in-ten chance that someone
      in a wheelchair won't be able to actually get to their train. Where I live
      in Central Brooklyn, the nearest ADA station is a half mile away, and the next
      two nearest stations are each a mile away. That's an obvious challenge for
      riders who need step-free access.
    </p>

    <MapAndSparklines />

    <p>
      The borough sparklines next to the map above show how often on average
      (calculated by minutes of operability in a 24-hour-day) the ADA-equipped
      stations in that borough are accessible, expressed as a percentage.
      Lawsuits against the MTA
      <a
        href="https://www.nycourts.gov/REPORTER/3dseries/2020/2020_03203.htm"
        target="_blank"
      >
        have alleged that
      </a>
      "nearly 80% of New York City's subway stations (360 out of 472) are not equipped
      with any vertical accessibility, other than stairs."
    </p>
    <!-- 
    <p>
      The 2022 dip in citywide operability (the notable anomaly in an otherwise
      upward trend) could also indicate that the MTA's reporting contains blind
      spots. The equipment documentation itself lists omissions from their
      availability estimates: elevators out for capital rehabilitation, and
      "most third-party elevators" are simply excluded from the count. This
      means the numbers shown may already be inflated on first impression.
    </p> -->
    <!-- 
    <Outages /> -->
    <!-- <p>
      Then there's the outage data. Unscheduled failures run nearly double the
      scheduled ones across most boroughs (except The Bronx, unscheduled
      equipment outages number only around two thousand more than scheduled
      outages since 2019). The 2022 dip might not reflect actual deterioration;
      it might simply reflect a year when the agency reported differently, or
      when maintenance schedules shifted in ways that changed what got counted
      as "operability."
    </p> -->
    <p>
      The upward trend, the borough-by-borough breakdown, the daily operability
      figures are all encouraging, but still limited. For straphangers who
      depend on ADA equipment, there's still plenty of room for improvement.
    </p>

    <hr style="margin-top:1.5rem" />

    <div class="colophon">
      <address>
        Like my other work, this project has benefitted from Ben Welsh's
        tutorials, namely on
        <a href="https://palewi.re/docs/first-automated-chart/" target="_blank">
          automating Datawrapper charts
        </a>
        and
        <a
          href="https://palewi.re/docs/go-big-with-github-actions/index.html"
          target="_blank"
        >
          using GitHub Actions
        </a>. The small multiples above
        <a
          href="https://github.com/njsmithfm/mta-ada/blob/main/.github/workflows/weekly-update.yml"
          target="_blank"
        >
          update each Monday
        </a>
        to extract any new data from the NYC Open Data portal using Python, Datawrapper's
        API, and GitHub Actions.
      </address>
    </div>
  </div>
</SiteShell>

<style>
  .mta {
    padding: 0 0 6rem;
    margin-top: 5.5rem;
    font-size: 1rem;
    line-height: 1.5;
    text-align: justify;
  }

  .mta .intro-emphasis {
    font-weight: 600;
  }

  .mta :global(.trends-title) {
    margin-top: 0;
    padding-top: 0;
    font-size: 1.5rem;
    font-weight: 600;
  }

  .mta :global(iframe) {
    display: block;
    margin: 0;
    border: none;
  }

  .mta a {
    color: inherit;
    text-decoration: underline;
  }

  .mta a:hover {
    color: rgb(255, 0, 212);
  }

  .mta :global(.layout),
  .mta :global(.side-by-side) {
    display: flex;
    gap: 20px;
  }

  .mta :global(.layout) {
    margin: 0 auto;
  }

  .mta :global(.side-by-side) {
    flex-wrap: wrap;
    justify-content: center;
  }

  .mta :global(.top-chart),
  .mta :global(.chart) {
    height: auto;
    padding: 12px;
    border: black solid 1px;
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  }

  .mta :global(.top-chart),
  .mta :global(.small-multiples) {
    margin: 1.5rem 0;
  }

  .mta :global(#hero-chart) {
    width: 100%;
  }

  .mta :global(#hero-chart iframe) {
    width: 800px;
    height: 504px;
  }

  .mta :global(.small-multiples) {
    display: flex;
    flex: 0 0 35%;
    flex-direction: column;
    gap: 15px;
  }

  .mta :global(.chart) {
    overflow: hidden !important;
  }

  .mta :global(.small-multiples iframe) {
    max-height: 144px;
    overflow: hidden !important;
  }

  .mta p {
    margin-top: 1rem;
    font-size: 1.15rem;
    line-height: 1.65rem;
  }

  .mta :global(.side-by-side .top-chart) {
    height: 450px;
  }

  .mta :global(.side-by-side .top-chart iframe) {
    height: 100%;
  }

  .colophon {
    margin: 2rem 0.25em;
    font-size: 0.775rem;
  }

  @media (max-width: 768px) {
    .mta :global(.layout),
    .mta :global(.side-by-side) {
      flex-direction: column;
      gap: 1rem;
    }

    .mta :global(.top-chart),
    .mta :global(.chart) {
      width: 100%;
      padding: 0.8rem;
    }

    .mta :global(.top-chart iframe),
    .mta :global(.chart iframe) {
      width: 100% !important;
      max-height: 500px;
    }

    .mta :global(#hero-chart) {
      padding: 0;
    }

    .mta :global(#hero-chart iframe) {
      height: 300px;
    }

    .mta :global(.small-multiples) {
      flex: 1 1 auto;
      max-width: 100%;
    }

    .mta :global(.small-multiples h2) {
      margin-bottom: 0.5rem;
      font-size: 1.3rem;
    }
  }
</style>
