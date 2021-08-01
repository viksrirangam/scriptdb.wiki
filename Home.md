
  <link rel="stylesheet" type="text/css" href="//fonts.googleapis.com/css?family=Bitter" />
  <style>
    h1 {
      font-family: Bitter;
      font-size: 24px;
      font-style: normal;
      font-variant: normal;
      font-weight: 700;
      line-height: 26.4px;
    }

    h3 {
      font-family: Bitter;
      font-size: 14px;
      font-style: normal;
      font-variant: normal;
      font-weight: 700;
      line-height: 15.4px;
    }

    p {
      font-family: Bitter;
      font-size: 14px;
      font-style: normal;
      font-variant: normal;
      font-weight: 400;
      line-height: 20px;
    }

    blockquote {
      font-family: Bitter;
      font-size: 21px;
      font-style: normal;
      font-variant: normal;
      font-weight: 400;
      line-height: 30px;
    }

    pre {
      font-family: Bitter;
      font-size: 13px;
      font-style: normal;
      font-variant: normal;
      font-weight: 400;
      line-height: 18.5714px;
    }

    .container {
      display: grid;
      grid-template-columns: 1fr 1fr 1fr 1fr 1fr;
      grid-template-rows: 1.2fr 1.2fr 1fr;
      gap: 0px 0px;
      grid-auto-flow: row;
      grid-template-areas:
        "problem solution valueproposition unfairadv customersegments"
        "problem metrics valueproposition channels customersegments"
        "dummy dummy dummy dummy dummy";
    }

    .problem {
      grid-area: problem;
    }

    .solution {
      grid-area: solution;
    }

    .metrics {
      grid-area: metrics;
    }

    .valueproposition {
      grid-area: valueproposition;
    }

    .unfairadv {
      grid-area: unfairadv;
    }

    .channels {
      grid-area: channels;
    }

    .customersegments {
      grid-area: customersegments;
    }

    .dummy {
      display: grid;
      grid-template-columns: 1fr 1fr;
      grid-template-rows: 1fr;
      gap: 0px 0px;
      grid-auto-flow: row;
      grid-template-areas:
        "coststructure revenuestreams";
      grid-area: dummy;
    }

    .coststructure {
      grid-area: coststructure;
    }

    .revenuestreams {
      grid-area: revenuestreams;
    }


    html,
    body,
    .container {
      height: 100%;
      margin: 0;
    }

    /* For presentation only, no need to copy the code below */

    .container * {
      position: relative;
    }

    .container *:after {
      /* content: attr(class); */
      position: relative;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      text-transform: capitalize;
      color: cornflowerblue;
      font-size: xx-large;
      /* display: grid;
      align-items: center;
      justify-content: center; */
    }

    .container > div, .dummy > div {
      border: 1px solid #ccc;
    }

    .list div{
      border-radius: 4%;
      background-color: aliceblue;
      font-size: large;
      margin: 1%;
      padding: 1%;
    }

    .list p {
      font-weight: bold;
      font-size: larger;
      border: none;
      color: cornflowerblue;
      font-size: xx-large;
      text-transform: capitalize;
      line-height: inherit;
      margin: 0;
    }

    .container div .extra {
      position: absolute;
      bottom: 0;
      width: 96%;
      margin: 1%;
      padding: 1%;
    }
  </style>

  <div class="container">
    <div class="problem list">
      <p>Problem</p>
      <div>No Direct Access to Global Stocks</div>
      <div>High Commissions</div>
      <div>Lack of Investment knowledge</div>

      <div class="extra list">
        <p>Competition:</p>
        <div>Vested</div>
        <div>Global Wealth</div>
      </div>
    </div>
    <div class="solution list">
      <p>Solution</p>
      <div>Easy to use Investment Platform</div>
      <div>Fractional Shares</div>
      <div>Low Fee & Low Commission</div>
      <div>SIP</div>
      <div>Small Minimum Investment</div>
      <div>Inexpensive Account Charges</div>
      <div>Investment Advisory</div>
    </div>
    <div class="metrics list">
      <p>Key Metrics</p>
      <div>1 Million active customers</div>
      <div>Break even in 12 months</div>
    </div>
    <div class="valueproposition list">
      <p>Unique Value Proposition</p>
      <div>SIP Facility</div>
    </div>
    <div class="unfairadv list">
      <p>Unfair Advantage</p>
      <div>First SIP Provider</div>
      <div class="extra list">
        <p>High Level Concept:</p>
        <div>we are bringing Robinhood to India!</div>
      </div>
    </div>
    <div class="channels list">
      <p>Channels</p>
      <div>Local Banks</div>
      <div>Local Stock Broking Firms</div>
      <div>Policybazar.com like apps.</div>
      <div>Social Media, specifically, including local apps/chat platforms.</div>
      <div>Social Media channelson Youtube, blogs</div>
      <div>Specialized TV Programs on Local News Channels</div>
      <div>Classic Media Advertizing</div>
    </div>
    <div class="customersegments list">
      <p>Customer Segments</p>
      <div>IT Employees</div>
      <div>Professionals</div>
      <div>Students</div>
      <div>Home Makers</div>

      <div class="extra list">
        <p>Early Adopters:</p>
        <div>Private Sector Professionals</div>
        <div>High Paid Professionals</div>
        <div>College Students</div>
        <div>Home Makers</div>
      </div>
    </div>
    <div class="dummy">
      <div class="coststructure list">
        <p>Cost Structure</p>
        <div>Product Dev/Maintenance Cost</div>
        <div>
          Employee for Advisory/Learning
        </div>
        <div>Operations</div>
      </div>
      <div class="revenuestreams list">
        <p>Revenue Streams</p>
        <div>
          Commission per Transaction
        </div>
        <div>Paid Speciality Advisory</div>
        <div>Subscription Tiers</div>
      </div>
    </div>
  </div>