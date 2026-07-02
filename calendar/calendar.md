<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@500;700;800&family=Nunito:wght@400;600;700;800&display=swap" rel="stylesheet">
<style>
  .cal-page { font-family: 'Nunito', 'Segoe UI', sans-serif; background: #F4F2EE; padding: 40px 16px 64px; }
  .cal-inner { max-width: 820px; margin: 0 auto; }
  .cal-title { font-family: 'Baloo 2', 'Nunito', sans-serif; font-weight: 800; font-size: 40px; color: #33312D; text-align: center; letter-spacing: -0.5px; margin: 0; }
  .cal-subtitle { font-size: 16px; font-weight: 600; color: #6E6A63; text-align: center; margin: 4px 0 24px; }
  .cal-legend { background: #fff; border-radius: 16px; padding: 12px 20px; margin: 0 0 36px; text-align: center; box-shadow: 0 2px 10px rgba(0,0,0,0.05); }
  .cal-legend span.item { display: inline-block; font-size: 13px; font-weight: 700; margin: 4px 10px; white-space: nowrap; }
  .cal-legend i { display: inline-block; width: 10px; height: 10px; border-radius: 50%; margin-right: 6px; }
  .item.meeting { color: #2B4E8C; } i.meeting { background: #4C7DD9; }
  .item.team { color: #6B3A99; } i.team { background: #AA5CD3; }
  .item.deadline { color: #A03D2E; } i.deadline { background: #E06552; }
  .item.holiday { color: #2A6B45; } i.holiday { background: #3FA46A; }
  .item.personal { color: #8A6414; } i.personal { background: #D99A2B; }
  .cal-sheet { background: #fff; border-radius: 28px; padding: 28px; margin: 0 0 44px; box-shadow: 0 8px 28px rgba(0,0,0,0.07); }
  .cal-month { display: inline-block; font-family: 'Baloo 2', 'Nunito', sans-serif; font-weight: 800; font-size: 26px; padding: 8px 22px; border-radius: 16px; margin: 0 0 18px; }
  .cal-month.blue { background: #EDF2FC; color: #2F4F94; }
  .cal-month.purple { background: #F6EDFA; color: #71409C; }
  .cal-month.coral { background: #FCEEEB; color: #A6442F; }
  .cal-month.green { background: #EAF6EF; color: #2E7049; }
  .cal-month.amber { background: #FBF3E2; color: #8F6A1A; }
  table.cal { width: 100%; border-collapse: separate; border-spacing: 5px; table-layout: fixed; }
  table.cal th { font-size: 12px; font-weight: 800; letter-spacing: 0.5px; color: #6E6A63; padding: 4px 0; text-align: center; border: none; background: none; }
  table.cal th.wkend { color: #B0674F; }
  table.cal td { vertical-align: top; height: 112px; border-radius: 14px; border: 1px solid #E7E4DF; background: #fff; padding: 7px; }
  table.cal td.blank { border: none; background: transparent; }
  table.cal td.wkend { background: #F7F5F2; }
  .daynum { font-family: 'Baloo 2', 'Nunito', sans-serif; font-weight: 700; font-size: 17px; color: #3A3833; margin: 0 0 4px; }
  .ev { display: block; border-radius: 7px; padding: 3px 7px; font-size: 11px; font-weight: 700; line-height: 1.25; margin: 0 0 3px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .ev i { display: inline-block; width: 6px; height: 6px; border-radius: 50%; margin: 0 5px 1px 0; }
  .ev.meeting { background: #E9F0FB; color: #2B4E8C; }
  .ev.team { background: #F4EAFA; color: #6B3A99; }
  .ev.deadline { background: #FBEAE7; color: #A03D2E; }
  .ev.holiday { background: #E7F4EC; color: #2A6B45; }
  .ev.personal { background: #FAF0DC; color: #8A6414; }
  .lines { height: 100%; min-height: 14px; background-image: repeating-linear-gradient(to bottom, transparent, transparent 17px, #E3E0DA 18px); }
  .cal-foot { text-align: center; font-size: 13px; color: #8B867E; }
</style>
<div class="cal-page">
<div class="cal-inner">
  <h1 class="cal-title">Team Calendar</h1>
  <div class="cal-subtitle">July – December 2026</div>
  <div class="cal-legend">
    <span class="item meeting"><i class="meeting"></i>Meeting</span>
    <span class="item team"><i class="team"></i>Team</span>
    <span class="item deadline"><i class="deadline"></i>Deadline</span>
    <span class="item holiday"><i class="holiday"></i>Holiday</span>
    <span class="item personal"><i class="personal"></i>Personal</span>
  </div>
  <div class="cal-sheet">
    <div class="cal-month blue">July 2026</div>
    <table class="cal">
      <tr>
        <th>MON</th>
        <th>TUE</th>
        <th>WED</th>
        <th>THU</th>
        <th>FRI</th>
        <th class="wkend">SAT</th>
        <th class="wkend">SUN</th>
      </tr>
      <tr>
        <td class="blank"></td>
        <td class="blank"></td>
        <td>
          <div class="daynum">1</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">2</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">3</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">4</div>
          <span class="ev holiday"><i class="holiday"></i>Independence Day</span>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">5</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">6</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">7</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">8</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">9</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">10</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">11</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">12</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">13</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">14</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">15</div>
          <span class="ev meeting"><i class="meeting"></i>Client Kickoff</span>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">16</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">17</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">18</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">19</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">20</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">21</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">22</div>
          <span class="ev deadline"><i class="deadline"></i>Sprint Review</span>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">23</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">24</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">25</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">26</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">27</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">28</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">29</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">30</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">31</div>
          <div class="lines"></div>
        </td>
        <td class="blank"></td>
        <td class="blank"></td>
      </tr>
    </table>
  </div>
  <div class="cal-sheet">
    <div class="cal-month purple">August 2026</div>
    <table class="cal">
      <tr>
        <th>MON</th>
        <th>TUE</th>
        <th>WED</th>
        <th>THU</th>
        <th>FRI</th>
        <th class="wkend">SAT</th>
        <th class="wkend">SUN</th>
      </tr>
      <tr>
        <td class="blank"></td>
        <td class="blank"></td>
        <td class="blank"></td>
        <td class="blank"></td>
        <td class="blank"></td>
        <td class="wkend">
          <div class="daynum">1</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">2</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">3</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">4</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">5</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">6</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">7</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">8</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">9</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">10</div>
          <span class="ev team"><i class="team"></i>Team Offsite</span>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">11</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">12</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">13</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">14</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">15</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">16</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">17</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">18</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">19</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">20</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">21</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">22</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">23</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">24</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">25</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">26</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">27</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">28</div>
          <span class="ev deadline"><i class="deadline"></i>Quarterly Report</span>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">29</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">30</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">31</div>
          <div class="lines"></div>
        </td>
        <td class="blank"></td>
        <td class="blank"></td>
        <td class="blank"></td>
        <td class="blank"></td>
        <td class="blank"></td>
        <td class="blank"></td>
      </tr>
    </table>
  </div>
  <div class="cal-sheet">
    <div class="cal-month coral">September 2026</div>
    <table class="cal">
      <tr>
        <th>MON</th>
        <th>TUE</th>
        <th>WED</th>
        <th>THU</th>
        <th>FRI</th>
        <th class="wkend">SAT</th>
        <th class="wkend">SUN</th>
      </tr>
      <tr>
        <td class="blank"></td>
        <td>
          <div class="daynum">1</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">2</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">3</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">4</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">5</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">6</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">7</div>
          <span class="ev holiday"><i class="holiday"></i>Labor Day</span>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">8</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">9</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">10</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">11</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">12</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">13</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">14</div>
          <span class="ev meeting"><i class="meeting"></i>All-Hands Meeting</span>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">15</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">16</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">17</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">18</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">19</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">20</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">21</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">22</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">23</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">24</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">25</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">26</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">27</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">28</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">29</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">30</div>
          <span class="ev deadline"><i class="deadline"></i>Q3 Close</span>
          <div class="lines"></div>
        </td>
        <td class="blank"></td>
        <td class="blank"></td>
        <td class="blank"></td>
        <td class="blank"></td>
      </tr>
    </table>
  </div>
  <div class="cal-sheet">
    <div class="cal-month green">October 2026</div>
    <table class="cal">
      <tr>
        <th>MON</th>
        <th>TUE</th>
        <th>WED</th>
        <th>THU</th>
        <th>FRI</th>
        <th class="wkend">SAT</th>
        <th class="wkend">SUN</th>
      </tr>
      <tr>
        <td class="blank"></td>
        <td class="blank"></td>
        <td class="blank"></td>
        <td>
          <div class="daynum">1</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">2</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">3</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">4</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">5</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">6</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">7</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">8</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">9</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">10</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">11</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">12</div>
          <span class="ev deadline"><i class="deadline"></i>Product Launch</span>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">13</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">14</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">15</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">16</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">17</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">18</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">19</div>
          <span class="ev team"><i class="team"></i>Team Building Day</span>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">20</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">21</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">22</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">23</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">24</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">25</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">26</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">27</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">28</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">29</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">30</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">31</div>
          <span class="ev holiday"><i class="holiday"></i>Halloween</span>
          <div class="lines"></div>
        </td>
        <td class="blank"></td>
      </tr>
    </table>
  </div>
  <div class="cal-sheet">
    <div class="cal-month amber">November 2026</div>
    <table class="cal">
      <tr>
        <th>MON</th>
        <th>TUE</th>
        <th>WED</th>
        <th>THU</th>
        <th>FRI</th>
        <th class="wkend">SAT</th>
        <th class="wkend">SUN</th>
      </tr>
      <tr>
        <td class="blank"></td>
        <td class="blank"></td>
        <td class="blank"></td>
        <td class="blank"></td>
        <td class="blank"></td>
        <td class="blank"></td>
        <td class="wkend">
          <div class="daynum">1</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">2</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">3</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">4</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">5</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">6</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">7</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">8</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">9</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">10</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">11</div>
          <span class="ev holiday"><i class="holiday"></i>Veterans Day</span>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">12</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">13</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">14</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">15</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">16</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">17</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">18</div>
          <span class="ev meeting"><i class="meeting"></i>Budget Review</span>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">19</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">20</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">21</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">22</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">23</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">24</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">25</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">26</div>
          <span class="ev holiday"><i class="holiday"></i>Thanksgiving</span>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">27</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">28</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">29</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">30</div>
          <div class="lines"></div>
        </td>
        <td class="blank"></td>
        <td class="blank"></td>
        <td class="blank"></td>
        <td class="blank"></td>
        <td class="blank"></td>
        <td class="blank"></td>
      </tr>
    </table>
  </div>
  <div class="cal-sheet">
    <div class="cal-month blue">December 2026</div>
    <table class="cal">
      <tr>
        <th>MON</th>
        <th>TUE</th>
        <th>WED</th>
        <th>THU</th>
        <th>FRI</th>
        <th class="wkend">SAT</th>
        <th class="wkend">SUN</th>
      </tr>
      <tr>
        <td class="blank"></td>
        <td>
          <div class="daynum">1</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">2</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">3</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">4</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">5</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">6</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">7</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">8</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">9</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">10</div>
          <span class="ev team"><i class="team"></i>Holiday Party</span>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">11</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">12</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">13</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">14</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">15</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">16</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">17</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">18</div>
          <span class="ev deadline"><i class="deadline"></i>Year-End Review</span>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">19</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">20</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">21</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">22</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">23</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">24</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">25</div>
          <span class="ev holiday"><i class="holiday"></i>Christmas Day</span>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">26</div>
          <div class="lines"></div>
        </td>
        <td class="wkend">
          <div class="daynum">27</div>
          <div class="lines"></div>
        </td>
      </tr>
      <tr>
        <td>
          <div class="daynum">28</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">29</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">30</div>
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">31</div>
          <span class="ev holiday"><i class="holiday"></i>New Year's Eve</span>
          <div class="lines"></div>
        </td>
        <td class="blank"></td>
        <td class="blank"></td>
        <td class="blank"></td>
      </tr>
    </table>
  </div>
  <div class="cal-foot">Blank lines in each day are for jotting down additional notes or events.</div>
</div>
</div>
