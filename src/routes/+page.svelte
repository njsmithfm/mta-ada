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
    <h1>Assessing MTA Accessibility</h1>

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
      that the MTA leaves much to be desired for disabled riders.
    </p>
    <p>
      Where I live, the nearest ADA-compliant station is a half mile away, and
      the next two nearest options are each roughly a mile away. It presents an
      obvious and significant challenge for mobility-limited riders, and despite
      the upward trend, many commuters remain left out. And while 90%
      reliability systemwide can <i>seem</i> good, it does also suggest a one-in-ten
      chance that someone in a wheelchair won't be able to get to their train.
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

    <p>
      The 2022 dip in citywide operability (the notable anomaly in an otherwise
      upward trend) could also indicate that the MTA's reporting contains blind
      spots. The equipment documentation itself lists omissions from their
      availability estimates: elevators out for capital rehabilitation, and
      "most third-party elevators" are simply excluded from the count. This
      means the numbers shown may already be inflated on first impression.
    </p>

    <Outages />
    <p>
      Then there's the outage data. Unscheduled failures run nearly double the
      scheduled ones across most boroughs (except The Bronx, unscheduled
      equipment outages number only around two thousand more than scheduled
      outages since 2019). The 2022 dip might not reflect actual deterioration;
      it might simply reflect a year when the agency reported differently, or
      when maintenance schedules shifted in ways that changed what got counted
      as "operability."
    </p>
    <p>
      To sum up, the upward trend, the borough-by-borough breakdown, the daily
      operability figures are all encouraging, but still limited. For
      straphangers who depend on ADA equipment, there's still plenty of room for
      improvement.
    </p>

    <hr style="margin-top:1.5rem" />

    <div class="colophon">
      <address>
        This project has benefitted from Ben Welsh's many excellent tutorials,
        namely
        <a href="https://palewi.re/docs/first-automated-chart/" target="_blank">
          automating Datawrapper charts
        </a>
        and
        <a
          href="https://palewi.re/docs/go-big-with-github-actions/index.html"
          target="_blank"
        >
          GitHub Actions
        </a>. The small multiples above
        <a href="https://github.com/njsmithfm/MTA_ADA" target="_blank">
          update automatically each Monday
        </a>
        to extract any new data from the NYC Open Data portal using Python, Datawrapper's
        API, and GitHub Actions.
      </address>
    </div>
  </div>
</SiteShell>
