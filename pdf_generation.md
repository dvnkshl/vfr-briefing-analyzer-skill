# PDF generation

This reference covers how to produce the kneeboard PDF and long-form reference PDF using `reportlab`. Read when the user requests a PDF.

## Setup

```python
# Install if needed
# pip install reportlab --break-system-packages

from reportlab.lib.pagesizes import LETTER, A4
from reportlab.lib.units import inch, mm
from reportlab.lib.styles import getSampleStyleSheet, ParagraphStyle
from reportlab.lib.enums import TA_LEFT, TA_CENTER, TA_RIGHT
from reportlab.lib.colors import black, white, HexColor
from reportlab.platypus import (
    SimpleDocTemplate, Paragraph, Spacer, PageBreak, Table, TableStyle,
    KeepTogether, Image
)
from reportlab.pdfgen import canvas
```

Page size: default to LETTER for North American pilots, A4 elsewhere. Ask if unclear from context.

## Kneeboard PDF — implementation

Two pages. Designed to be printed, folded, and tucked in a kneeboard. Margins tight (0.4 inch / 10 mm) to maximize content area. Sans-serif font, large enough to read in turbulence under red lighting.

### Layout decisions

- **Font:** Helvetica (built into reportlab, no font file needed)
- **Body size:** 11 pt for body, 9 pt for compact tables
- **Heading size:** 14 pt for major sections, 12 pt for minor
- **Critical numbers:** 24-32 pt bold, centered (recommended altitude, verdict)
- **Color:** Black on white. One accent color for warnings (`HexColor('#A32D2D')` — dark red, readable under red light)
- **Lines:** 0.5 pt black for all separators

### Page 1 — front

Sections in order:
1. **Header bar** — origin → destination, date, planned ETD/ETA. Right side: aircraft type and registration if known.
2. **Verdict** — one or two sentences, 14 pt, in a light gray box. The primary takeaway.
3. **Recommended altitude** — large bold number, centered, 32 pt. Below it: "highest ridge + buffer" reasoning in small text.
4. **Wind summary** — three rows: surface, ridge height, above ridge. Direction in degrees, speed in knots. From the FD or cross-section.
5. **Hazard segments** — table with three columns: segment, phenomenon, what to do. Up to five rows.

### Page 2 — back

Sections in order:
1. **Frequencies** — table with two columns: name (e.g., "Vancouver Terminal North"), frequency. In order of expected use.
2. **Diversions** — table with four columns: airport, distance, runway, frequency. 3-4 rows for the en-route phase.
3. **Critical NOTAMs** — bullet list, only the ones that materially affect this flight.
4. **Emergency outs** — short bulleted list: what to do if forced to climb, descend, or divert by turbulence or weather.

### Reference template

```python
def build_kneeboard(output_path, briefing_data):
    """
    briefing_data is a dict with keys:
      origin, destination, date, etd, eta, aircraft_type, aircraft_reg,
      verdict, recommended_altitude, altitude_reasoning,
      winds (list of dicts: altitude, direction, speed),
      hazards (list of dicts: segment, phenomenon, action),
      frequencies (list of dicts: name, freq),
      diversions (list of dicts: airport, distance, runway, freq),
      notams (list of strings),
      emergency_outs (list of strings)
    """
    doc = SimpleDocTemplate(
        output_path, pagesize=LETTER,
        leftMargin=0.4*inch, rightMargin=0.4*inch,
        topMargin=0.4*inch, bottomMargin=0.4*inch,
    )
    styles = getSampleStyleSheet()
    
    # Custom styles
    h_style = ParagraphStyle('H', parent=styles['Heading2'], fontSize=14, 
                             spaceAfter=6, fontName='Helvetica-Bold')
    big_num = ParagraphStyle('BigNum', parent=styles['Normal'], fontSize=32,
                             alignment=TA_CENTER, fontName='Helvetica-Bold',
                             spaceAfter=2, spaceBefore=8)
    body = ParagraphStyle('Body', parent=styles['Normal'], fontSize=11,
                          fontName='Helvetica', spaceAfter=4)
    small = ParagraphStyle('Small', parent=styles['Normal'], fontSize=9,
                           fontName='Helvetica', textColor=HexColor('#444444'))
    warning = ParagraphStyle('Warning', parent=styles['Normal'], fontSize=11,
                             fontName='Helvetica-Bold', 
                             textColor=HexColor('#A32D2D'))
    
    story = []
    
    # Header
    header_data = [[
        Paragraph(f"<b>{briefing_data['origin']} → {briefing_data['destination']}</b>",
                  ParagraphStyle('HdrLeft', parent=body, fontSize=12,
                                 fontName='Helvetica-Bold')),
        briefing_data['date'],
        f"ETD {briefing_data['etd']}  ETA {briefing_data['eta']}",
    ]]
    header_tbl = Table(header_data, colWidths=[2.5*inch, 2*inch, 2.7*inch])
    header_tbl.setStyle(TableStyle([
        ('FONT', (0,0), (-1,-1), 'Helvetica', 11),
        ('BOTTOMPADDING', (0,0), (-1,-1), 4),
        ('LINEBELOW', (0,0), (-1,-1), 1, black),
    ]))
    story.append(header_tbl)
    story.append(Spacer(1, 8))
    
    # Verdict box
    story.append(Paragraph(briefing_data['verdict'], 
                           ParagraphStyle('Verdict', parent=body, 
                                          fontSize=12, fontName='Helvetica-Bold',
                                          backColor=HexColor('#F0F0F0'),
                                          borderPadding=8, spaceAfter=10)))
    
    # Big altitude number
    story.append(Paragraph("Recommended altitude", h_style))
    story.append(Paragraph(briefing_data['recommended_altitude'], big_num))
    story.append(Paragraph(briefing_data['altitude_reasoning'], small))
    story.append(Spacer(1, 12))
    
    # Wind summary table
    story.append(Paragraph("Winds", h_style))
    wind_rows = [['Altitude', 'Direction', 'Speed']]
    for w in briefing_data['winds']:
        wind_rows.append([w['altitude'], w['direction'], w['speed']])
    wind_tbl = Table(wind_rows, colWidths=[2*inch, 2*inch, 2*inch])
    wind_tbl.setStyle(TableStyle([
        ('FONT', (0,0), (-1,0), 'Helvetica-Bold', 11),
        ('FONT', (0,1), (-1,-1), 'Helvetica', 11),
        ('LINEBELOW', (0,0), (-1,0), 0.5, black),
        ('BOTTOMPADDING', (0,0), (-1,-1), 4),
    ]))
    story.append(wind_tbl)
    story.append(Spacer(1, 12))
    
    # Hazard segments
    story.append(Paragraph("Hazards by segment", h_style))
    hazard_rows = [['Segment', 'Phenomenon', 'Action']]
    for h in briefing_data['hazards']:
        hazard_rows.append([h['segment'], h['phenomenon'], h['action']])
    hazard_tbl = Table(hazard_rows, colWidths=[2*inch, 2.5*inch, 2.5*inch])
    hazard_tbl.setStyle(TableStyle([
        ('FONT', (0,0), (-1,0), 'Helvetica-Bold', 10),
        ('FONT', (0,1), (-1,-1), 'Helvetica', 10),
        ('VALIGN', (0,0), (-1,-1), 'TOP'),
        ('LINEBELOW', (0,0), (-1,0), 0.5, black),
        ('BOTTOMPADDING', (0,0), (-1,-1), 4),
    ]))
    story.append(hazard_tbl)
    
    # Page break
    story.append(PageBreak())
    
    # Page 2: Frequencies
    story.append(Paragraph("Frequencies", h_style))
    freq_rows = [['Name', 'Frequency']]
    for f in briefing_data['frequencies']:
        freq_rows.append([f['name'], f['freq']])
    freq_tbl = Table(freq_rows, colWidths=[4*inch, 3*inch])
    freq_tbl.setStyle(TableStyle([
        ('FONT', (0,0), (-1,0), 'Helvetica-Bold', 11),
        ('FONT', (0,1), (-1,-1), 'Helvetica', 11),
        ('LINEBELOW', (0,0), (-1,0), 0.5, black),
        ('BOTTOMPADDING', (0,0), (-1,-1), 4),
    ]))
    story.append(freq_tbl)
    story.append(Spacer(1, 12))
    
    # Diversions
    story.append(Paragraph("Diversions", h_style))
    div_rows = [['Airport', 'Distance', 'Runway', 'Freq']]
    for d in briefing_data['diversions']:
        div_rows.append([d['airport'], d['distance'], d['runway'], d['freq']])
    div_tbl = Table(div_rows, colWidths=[2*inch, 1.5*inch, 1.5*inch, 2*inch])
    div_tbl.setStyle(TableStyle([
        ('FONT', (0,0), (-1,0), 'Helvetica-Bold', 11),
        ('FONT', (0,1), (-1,-1), 'Helvetica', 11),
        ('LINEBELOW', (0,0), (-1,0), 0.5, black),
        ('BOTTOMPADDING', (0,0), (-1,-1), 4),
    ]))
    story.append(div_tbl)
    story.append(Spacer(1, 12))
    
    # NOTAMs
    if briefing_data.get('notams'):
        story.append(Paragraph("NOTAMs", h_style))
        for notam in briefing_data['notams']:
            story.append(Paragraph(f"• {notam}", body))
        story.append(Spacer(1, 12))
    
    # Emergency outs
    story.append(Paragraph("If things go wrong", h_style))
    for out in briefing_data['emergency_outs']:
        story.append(Paragraph(f"• {out}", body))
    
    doc.build(story)
    return output_path
```

## Long-form reference PDF — implementation

Multi-page, designed for study and reference. Embed schematic diagrams as PNG images (render the SVG with a converter, or generate PNGs directly with `reportlab.graphics`).

### Recommended structure

```python
def build_reference(output_path, briefing_data):
    doc = SimpleDocTemplate(
        output_path, pagesize=LETTER,
        leftMargin=0.75*inch, rightMargin=0.75*inch,
        topMargin=0.75*inch, bottomMargin=0.75*inch,
    )
    styles = getSampleStyleSheet()
    h1 = ParagraphStyle('H1', parent=styles['Heading1'], fontSize=18, spaceAfter=10)
    h2 = ParagraphStyle('H2', parent=styles['Heading2'], fontSize=14, spaceAfter=8)
    body = ParagraphStyle('Body', parent=styles['Normal'], fontSize=11, 
                          leading=15, spaceAfter=6)
    
    story = []
    
    # Title page material
    story.append(Paragraph(f"VFR briefing: {briefing_data['origin']} → "
                           f"{briefing_data['destination']}", h1))
    story.append(Paragraph(f"Date: {briefing_data['date']} | "
                           f"Aircraft: {briefing_data.get('aircraft_type', 'N/A')}", body))
    story.append(Spacer(1, 12))
    
    # 1. Executive summary
    story.append(Paragraph("1. Executive summary", h2))
    story.append(Paragraph(briefing_data['verdict'], body))
    story.append(Spacer(1, 8))
    
    # 2. Route overview
    story.append(Paragraph("2. Route overview", h2))
    story.append(Paragraph(briefing_data['route_overview'], body))
    
    # 3. Segment-by-segment analysis
    story.append(Paragraph("3. Segment analysis", h2))
    for segment in briefing_data['segment_analysis']:
        story.append(Paragraph(f"<b>{segment['name']}</b>", body))
        story.append(Paragraph(segment['analysis'], body))
        story.append(Spacer(1, 4))
    
    # 4. Aerodynamics (instructor mode)
    story.append(PageBreak())
    story.append(Paragraph("4. The aerodynamics", h2))
    for topic in briefing_data['aerodynamics']:
        story.append(Paragraph(f"<b>{topic['title']}</b>", body))
        story.append(Paragraph(topic['explanation'], body))
        if topic.get('image_path'):
            story.append(Image(topic['image_path'], width=6*inch, height=3*inch))
        story.append(Spacer(1, 8))
    
    # 5. Day vs. night (if relevant)
    if briefing_data.get('diurnal_analysis'):
        story.append(Paragraph("5. Day vs. night picture", h2))
        story.append(Paragraph(briefing_data['diurnal_analysis'], body))
    
    # 6. Pre-flight check items
    story.append(Paragraph("6. Pre-flight check items", h2))
    for item in briefing_data['preflight_checks']:
        story.append(Paragraph(f"• {item}", body))
    
    # 7. Diversion plan
    story.append(Paragraph("7. Diversion plan", h2))
    div_rows = [['Airport', 'Bearing/Dist', 'Runway', 'Fuel', 'Freq']]
    for d in briefing_data['diversions']:
        div_rows.append([d['airport'], d['distance'], d['runway'], 
                         d.get('fuel', '—'), d['freq']])
    div_tbl = Table(div_rows)
    div_tbl.setStyle(TableStyle([
        ('FONT', (0,0), (-1,0), 'Helvetica-Bold', 10),
        ('FONT', (0,1), (-1,-1), 'Helvetica', 10),
        ('LINEBELOW', (0,0), (-1,0), 0.5, black),
        ('BOTTOMPADDING', (0,0), (-1,-1), 4),
    ]))
    story.append(div_tbl)
    
    # 8. References
    story.append(Paragraph("8. References", h2))
    for ref in briefing_data['references']:
        story.append(Paragraph(f"• {ref}", body))
    
    doc.build(story)
    return output_path
```

## Embedding diagrams

For embedded schematic diagrams in the long-form PDF:

### Option A — Render SVG with the visualizer first, screenshot or convert

When the visualizer has produced an SVG diagram in the conversation, the user can save the rendered image. For automated PDF generation, the cleanest path is to convert SVG to PNG with `cairosvg`:

```python
import cairosvg
cairosvg.svg2png(bytestring=svg_str.encode('utf-8'), 
                 write_to='/tmp/diagram.png', 
                 output_width=1200)
```

Then embed in reportlab:
```python
from reportlab.platypus import Image
story.append(Image('/tmp/diagram.png', width=6*inch, height=3*inch))
```

### Option B — Draw directly with reportlab.graphics

For simple cross-sections (single ridge, wave + rotor):
```python
from reportlab.graphics.shapes import Drawing, Rect, Polygon, Line, String
from reportlab.lib.colors import HexColor

def make_wave_rotor_diagram():
    d = Drawing(500, 250)
    # Sky background
    d.add(Rect(0, 0, 500, 250, fillColor=HexColor('#E6F1FB'), strokeColor=None))
    # Terrain
    d.add(Polygon([0,250, 200,250, 280,80, 360,250, 500,250], 
                  fillColor=HexColor('#5F5E5A'), strokeColor=None))
    # Wave aloft
    # ... etc
    return d
```

Cross-section diagrams of moderate complexity work well with reportlab's drawing API. For the wave + rotor cartoon used in instructor mode, this is fastest.

## File handling

Save PDFs to `/mnt/user-data/outputs/` so the user can download them:

```python
output_path = f"/mnt/user-data/outputs/{origin}_{destination}_{date}_kneeboard.pdf"
build_kneeboard(output_path, briefing_data)
```

After saving, present with `present_files`:
```python
# Use the present_files tool to make it accessible
```

## What to include vs. what to leave out

The kneeboard PDF should fit in two pages. Hard limits:
- **Maximum 5 hazard segments** — the most consequential ones
- **Maximum 8 frequencies** — only what the pilot will actually use
- **Maximum 4 diversions** — closer ones, with relevant detail
- **Maximum 6 NOTAMs** — only operationally significant ones (no informational notices, no closed taxiways unless they affect this flight)

If the briefing has more material than fits, summarize and reference. The kneeboard is for the cockpit — fast access to the critical decisions, not a dump of every data point.

The long-form reference can be as long as needed (typically 8-15 pages). It's for the iPad and the post-flight review.

## Defensive practices

Always:

1. **Verify input data is present** before calling `build_kneeboard`. Missing fields will crash. Use `.get()` with defaults.
2. **Mark the document as decision support, not authoritative**. Add a footer line: *"Decision support — verify all data with current sources. Pilot is responsible for the flight."*
3. **Include a generation timestamp** so the pilot knows the briefing's age.
4. **Don't fabricate frequencies, NOTAMs, or runway data** the briefing didn't supply. Use "—" or "verify on VTA" rather than guessing.
