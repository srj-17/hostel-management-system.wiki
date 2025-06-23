# Feasibility Analysis

## Functional And Non-Functional requirements of the system

### Functional requirements:

1. Student registration: the system should allow the hostel staff to
   register students when they are enrolled into the hostel with details
   such as name, email, phone number and so on.
2. Browse and allocate accommodation: the hostel staff should be able to
   browse the available beds and allocate them to appropriate students after
   their registration. The staff should be able to see the beds which are
   allocated and which students they are allocated to as well as allow them
   to allocate the beds to new students when they arrive into the hostel.
3. Payment service: the hostel management system should allow the students
   which have paid their fees for that month to be registered into the system
   so that the staff may view that information for use at a later point in time.
   It should also allow the staff to see all the details of any student regarding
   the payment. however the system only allows for resisting the details of the
   payment and not allow for the full payment through the app itself.
4. Attendance management: as with the payment system the hostel management
   system should also all of the students attendance to be viewed on the webpage.
   Similarly the staff should be able to directly manipulate the attendance of
   each student everyday through the application. It should also be able to
   view the summary of attendances such as overall attendance summary of the
   student the attendance of all the students in the hostel for that day and so on.

### Non functional requirements:

- performance: the system should have a fast and responsive interface
  ensuring minimal delays in loading pages searching for accommodations
  and making bookings. It should be able to process large amounts of
  information through the database regarding the stored students the
  attendances and their payments.
- availability: the hostel management system should be as error free as
  possible and should be available for use for the hostel staff when they
  require to do so.
- reliability: as said in the above point about availability the hostel
  management system should be as free of bugs and system crisis it should have
  mechanism in place for error handling graceful degradation and efficient
  recovery in case of failures.
- usability: the hostel management system should be usable with user
  friendly interfaces easy navigation and registering processes.
- consistency: the system should be consistent across devices and should
  have a consistent interface.
- scalability: the system should be scale level meaning it should remain
  usable as the amount of students and beds in the hostel grows.

Due to limited time available for creating the entire system some parts
of the requirements have been compromised and not considered.
One of the major things that have not been considered is security as we
deemed did not necessary because the system was created for only one
user which is the hostel owner. Further more due to complications
regarding the registration of students, the timing of the arrivals
and the records of that information, assumption has been made about
the registration only happening on the first day of the month regardless
of in the student arrives in the hostel. The payment also has been
deemed to be verified under mutual trust as creating a system that
included the verification of payment seemed fairy complex for our
time constants.

## Schedule feasibility

![gantt chart for the project](./assets/gantt_chart.png)

The above gantt chart showcases the schedule feasibility of our project
Hotel Management System. The project started with a planning phase where
we formulated the problem and determined the objectives of the project.
After that we studied the existing system, we reviewed the literature
for the project and we created the Baseline Project Plan (BPP) and
the Project Scope Statement (PSS).

This marked the end of the planning phase. After that we proceeded to
the analysis phase where we gathered the requirements of the project.
We studied the feasibility, we created the process model (which is the DFD)
and the data model (which is the ER) simultaneously.

The implementation phase included creating priority modules and
databases and connecting them together for the final software.

After that we proceeded to the testing and evaluation phase where we
tested the system as individual modules in unit testing and integration of
modules in the integration testing. We also tested the system as a whole
under different operating systems.

After the testing and evaluation phase was completed and when we had
the confidence in the final product, we documented the system,
we referenced the sources, created the appendix for the project
and finally deployed the project.

## Technical feasibility

After a very long deliberation on what the capabilities of the current team
members were and what the technologies that could be learnt in the given
time frame were, we decided on the tools and technologies that would be the
most convenient for the current state of the team.

This laid us to choosing the following tools:

**_Version control tools:_**
Git, Github

**_Programming languages:_**
JavaScript, HTML, CSS, etc.

**_Libraries:_**
Expressjs, reactjs, prisma, etc.

**_Testing:_**
jest, vitest for unit testing.
postman, curl, httpie etc.

**_Database tools:_**
postgresql

Furthermore, as the project went on,
The team members learned the new tools and
technologies needed for the completion of the project.

## Operational feasibility

Since we have not found any system similar to the system
that we are going to implement for the current hostel,
there should be no problems regarding integrating the
current system with the existing system.

And furthermore, since the requirements were gathered after
asking various questionnaires and after many interviews with
the wholesale owners and the hostellers, the system is well
suited to be operated in the real world according to the
requirements.

We also considered the training required for the hostel staff
to operate the final system and concluded that since hostel
staff have basic understanding of how to use a computer a
smartphone and web applications, we concluded that our web
based hostel management system will be operationally feasible.

## Economic feasibility

![break even analysis](./assets/break_even_analysis.png)

The estimation for economic feasibility was was determined by calculating
the break even point and the return on investment for the project.

For calculating the cost for the project we estimated at the net present
value of cost for the initial development (i.e. the one time cost) will
be around 1 lakh rupees.
All the costs for maintenance, database, server are considered to be
recurring costs.
The npv of costs over the four years will be around 3.5 lakh rupees.

The benefits are mainly generated from the membership fees for the hostel.
Assuming that we have 50 students in the hostel every year and 150 rupees
is paid for the maintenance of the project each month from the fees paid
to the students per student, the NPV of the benefits over the period will
be around 4.5 lakhs.

For the break even analysis, we followed the calculated NPV of costs and
of benefits and found that the break even point is at 2 years and half.
Similarly, return on investment is expected to be around 2.8 or 28%
over the 4 years.
