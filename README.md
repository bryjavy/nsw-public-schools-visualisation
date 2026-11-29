# NSW Public Schools Data Visualisation

## Project overview
How does geography shape school provision, enrolment size and socio-educational equity across NSW public schools? Five visualisations answer the question and the report reads them together.

Built for BUSA8090 Data and Visualisation for Business (Master of Business Analytics, Macquarie University).

## Tools and stack
Python (pandas, NumPy) for cleaning and Tableau for the visuals.

## Key results
- Enrolment is strongly right-skewed. Most schools enrol fewer than 500 FTE students and a tail extends beyond 2,000.
- School type sets size. Secondary schools have the highest median enrolment and the widest spread.
- The link between school size and socio-educational advantage (ICSEA) reverses with remoteness. It is positive in Major Cities, flat in Inner Regional areas and steeply negative in Remote and Very Remote areas.
- Specialist schools are almost absent beyond Inner Regional areas, which points to a service gap for students with additional needs.

## How to navigate
- `Visualisation Data Cleaning.ipynb` standardises columns, converts placeholders to missing values, validates numeric bounds and coordinates, and resolves duplicates by school code.
- `Assessment 2 Final.twbx` is the Tableau workbook.

## Data
NSW Government public school locations and enrolment dataset. The CSV is not included.
