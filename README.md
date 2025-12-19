<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>AlignedCardio Site Structure</title>

  <style>
    body {
      font-family: Arial, Helvetica, sans-serif;
      background: #f7f9fb;
      margin: 0;
      padding: 40px;
      color: #1f2937;
    }

    h1 {
      text-align: center;
      margin-bottom: 40px;
    }

    .diagram {
      display: flex;
      justify-content: space-between;
      gap: 30px;
    }

    .column {
      background: #ffffff;
      border: 2px solid #cfe5f5;
      border-radius: 12px;
      padding: 20px;
      width: 32%;
    }

    .column h2 {
      text-align: center;
      background: #eaf4fb;
      padding: 10px;
      border-radius: 8px;
      margin-top: 0;
    }

    .box {
      border: 1.5px solid #b6d7ee;
      border-radius: 8px;
      padding: 10px 14px;
      margin-bottom: 12px;
      background: #ffffff;
    }

    .box strong {
      display: block;
      margin-bottom: 6px;
      color: #0f4c81;
    }

    ul {
      padding-left: 18px;
      margin: 6px 0 0 0;
    }

    li {
      margin-bottom: 6px;
      font-size: 14px;
    }

    .cta {
      color: #0f766e;
      font-weight: bold;
    }

    footer {
      text-align: center;
      margin-top: 40px;
      color: #6b7280;
      font-size: 14px;
    }

    @media (max-width: 1000px) {
      .diagram {
        flex-direction: column;
      }
      .column {
        width: 100%;
      }
    }
  </style>
</head>

<body>

  <h1>AlignedCardio.com – Website Structure Diagram</h1>

  <div class="diagram">

    <!-- HEADER -->
    <div class="column">
      <h2>Header (Navigation)</h2>

      <div class="box">
        <strong>Logo</strong>
        Home Link
      </div>

      <div class="box">
        <strong>About</strong>
        Leadership / Team
      </div>

      <div class="box">News / Newsroom</div>
      <div class="box">Our Model</div>
      <div class="box">Value-Based Care</div>
      <div class="box">Value-Based Partners</div>
      <div class="box">Why Join</div>
      <div class="box">Becoming a Partner</div>
      <div class="box">Careers</div>
      <div class="box">Research</div>
      <div class="box">For Providers</div>
      <div class="box">For Sponsors</div>
      <div class="box">Contact</div>
    </div>

    <!-- HOME -->
    <div class="column">
      <h2>Home (Landing Page)</h2>

      <div class="box">
        <strong>Hero Section (CTAs)</strong>
        <ul>
          <li class="cta">Explore Physician Partnerships</li>
          <li class="cta">Refer a Patient</li>
          <li class="cta">Contact Our Team</li>
          <li class="cta">Request a Consultation</li>
          <li class="cta">Join Our Team</li>
        </ul>
      </div>

      <div class="box">About Overview</div>
      <div class="box">Value-Based Care Snapshot</div>
      <div class="box">Support Services Summary</div>
      <div class="box">How We Partner (4-Step Process)</div>
      <div class="box">Testimonials / Social Proof</div>

      <div class="box">
        <strong>Main Pages</strong>
        <ul>
          <li>About Us → Leadership / Team</li>
          <li>Our Model → Physician-First Mission & Benefits</li>
          <li>Value-Based Care → Care Principles & Outcomes</li>
          <li>Value-Based Partners → Partnership Philosophy & Incentives</li>
          <li>Why Join → Benefits & Process</li>
          <li>Becoming a Partner → Apply</li>
          <li>Careers → Job Listings & Culture</li>
          <li>Research → Studies & Initiatives</li>
          <li>For Providers → Resources</li>
          <li>For Sponsors → Trial & Partnerships</li>
        </ul>
      </div>
    </div>

    <!-- FOOTER -->
    <div class="column">
      <h2>Footer</h2>

      <div class="box">
        <strong>Quick Links</strong>
        <ul>
          <li>About Us</li>
          <li>Our Model</li>
          <li>Partnership</li>
          <li>Team</li>
          <li>Newsroom</li>
        </ul>
      </div>

      <div class="box">
        <strong>Contact Information</strong>
        <ul>
          <li>Address</li>
          <li>Phone</li>
          <li>Email</li>
        </ul>
      </div>

      <div class="box">Social Media Icons</div>
      <div class="box">Copyright & Legal Info</div>
    </div>

  </div>

  <footer>
    © AlignedCardio.com – Site Structure Diagram
  </footer>

</body>
</html>
# Website-Structure-Aligncardio
