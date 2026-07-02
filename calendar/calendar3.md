<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@500;700;800&family=Nunito:wght@400;600;700;800&display=swap" rel="stylesheet">
<style>
  .cal-page { width: 1100px; font-family: 'Nunito', 'Segoe UI', sans-serif; background: #F4F2EE; padding: 40px 16px 64px; }
  .cal-inner { width: 1100px; max-width: none; margin-left: calc(50% - 550px); }
  .cal-title { font-family: 'Baloo 2', 'Nunito', sans-serif; font-weight: 800; font-size: 40px; color: #33312D; text-align: center; letter-spacing: -0.5px; margin: 0; }
  .cal-subtitle { font-size: 16px; font-weight: 600; color: #6E6A63; text-align: center; margin: 4px 0 24px; }
  .cal-legend { background: #fff; border-radius: 16px; padding: 12px 20px; margin: 0 0 36px; text-align: center; box-shadow: 0 2px 10px rgba(0,0,0,0.05); }
  .cal-legend span.item { display: inline-block; font-size: 13px; font-weight: 700; margin: 4px 6px; padding: 5px 14px; border-radius: 9px; white-space: nowrap; }
  .item.meeting { color: #2B4E8C; background: #E9F0FB; }
  .item.team { color: #6B3A99; background: #F4EAFA; }
  .item.deadline { color: #A03D2E; background: #FBEAE7; }
  .item.personal { color: #8A6414; background: #FAF0DC; }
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
  table.cal td { vertical-align: top; white-space: normal; height: 112px; border-radius: 14px; border: 1px solid #E7E4DF; background: #fff; padding: 7px; }
  table.cal td.blank { border: none; background: transparent; }
  table.cal td.wkend { background: #F7F5F2; }
  .daynum { font-family: 'Baloo 2', 'Nunito', sans-serif; font-weight: 700; font-size: 17px; color: #3A3833; margin: 0 0 4px; }
  .ev { display: block; border-radius: 7px; padding: 3px 7px; font-size: 11.5px; font-weight: 700; line-height: 1.3; margin: 0 0 3px; white-space: normal !important; overflow-wrap: break-word; word-break: break-word; }
  .ev.meeting { background: #E9F0FB; color: #2B4E8C; }
  .ev.team { background: #F4EAFA; color: #6B3A99; }
  .ev.deadline { background: #FBEAE7; color: #A03D2E; }
  .ev.personal { background: #FAF0DC; color: #8A6414; }
  .lines { height: 100%; min-height: 14px; background-image: repeating-linear-gradient(to bottom, transparent, transparent 17px, #E3E0DA 18px); }
  .cal-foot { text-align: center; font-size: 13px; color: #8B867E; }
</style>
<div class="cal-page">
<div class="cal-inner">
  <h1 class="cal-title">Kalendarz zespołu</h1>
  <div class="cal-subtitle">Lipiec – Grudzień 2026</div>
  <div class="cal-legend">
    <span class="item meeting">Spotkanie</span>
    <span class="item team">Zespół</span>
    <span class="item deadline">Termin</span>
    <span class="item personal">Prywatne</span>
  </div>
  <div class="cal-sheet">
    <div class="cal-month blue">Lipiec 2026</div>
    <table class="cal">
      <tr>
        <th>PON</th>
        <th>WT</th>
        <th>ŚR</th>
        <th>CZW</th>
        <th>PT</th>
        <th class="wkend">SOB</th>
        <th class="wkend">NDZ</th>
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
          <span class="ev meeting">Kickoff z klientem</span>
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
          <span class="ev deadline">Przegląd sprintu</span>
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
    <div class="cal-month purple">Sierpień 2026</div>
    <table class="cal">
      <tr>
        <th>PON</th>
        <th>WT</th>
        <th>ŚR</th>
        <th>CZW</th>
        <th>PT</th>
        <th class="wkend">SOB</th>
        <th class="wkend">NDZ</th>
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
          <span class="ev team">Wyjazd zespołowy</span>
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
          <span class="ev deadline">Raport kwartalny</span>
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
    <div class="cal-month coral">Wrzesień 2026</div>
    <table class="cal">
      <tr>
        <th>PON</th>
        <th>WT</th>
        <th>ŚR</th>
        <th>CZW</th>
        <th>PT</th>
        <th class="wkend">SOB</th>
        <th class="wkend">NDZ</th>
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
          <span class="ev meeting">Spotkanie całej firmy</span>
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
          <span class="ev deadline">Zamknięcie Q3</span>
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
    <div class="cal-month green">Październik 2026</div>
    <table class="cal">
      <tr>
        <th>PON</th>
        <th>WT</th>
        <th>ŚR</th>
        <th>CZW</th>
        <th>PT</th>
        <th class="wkend">SOB</th>
        <th class="wkend">NDZ</th>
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
          <span class="ev deadline">Premiera produktu</span>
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
          <span class="ev team">Dzień integracyjny</span>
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
          <div class="lines"></div>
        </td>
        <td class="blank"></td>
      </tr>
    </table>
  </div>
  <div class="cal-sheet">
    <div class="cal-month amber">Listopad 2026</div>
    <table class="cal">
      <tr>
        <th>PON</th>
        <th>WT</th>
        <th>ŚR</th>
        <th>CZW</th>
        <th>PT</th>
        <th class="wkend">SOB</th>
        <th class="wkend">NDZ</th>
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
          <span class="ev meeting">Przegląd budżetu</span>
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
    <div class="cal-month blue">Grudzień 2026</div>
    <table class="cal">
      <tr>
        <th>PON</th>
        <th>WT</th>
        <th>ŚR</th>
        <th>CZW</th>
        <th>PT</th>
        <th class="wkend">SOB</th>
        <th class="wkend">NDZ</th>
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
          <span class="ev team">Impreza świąteczna</span>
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
          <span class="ev deadline">Podsumowanie roku</span>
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
          <div class="lines"></div>
        </td>
        <td>
          <div class="daynum">31</div>
          <div class="lines"></div>
        </td>
        <td class="blank"></td>
        <td class="blank"></td>
        <td class="blank"></td>
      </tr>
    </table>
  </div>
  <div class="cal-foot">Puste linie w każdym dniu służą do zapisywania dodatkowych notatek i wydarzeń.</div>
</div>
</div>
