# TP2 — Recruitment Ontology

OWL 2 DL model of the recruitment process, following the [course practical session](https://github.com/bilalox-billy/euromed-graph-course/blob/main/session_7/TP/Practical%20Session%202%20Recruitment%20Ontology%20in%20Prot%C3%A9g%C3%A9.md).

**Ontology IRI:** `http://www.example.org/ontologies/recruitment`

- 49 primitive classes and 22 defined classes (71 named classes total).
- 15 disjoint class groups; job categories deliberately overlap.
- 25 object properties, 7 datatype properties, 3 property chains and 42 named individuals.
- Two covering axioms and an enumerated status class.
- Restricted numeric ranges, nested restrictions and cardinalities.

## Model

An application connects a candidate and a job posting. Interviews belong to applications. Property chains recover direct candidate-to-job and candidate-to-employer links, and propagate a job's location from city to country and region. The status enumeration is closed and its six members are distinct. The ontology deliberately does not record protected characteristics. `InternalCandidate` means a candidate who is an employee of some organisation, not necessarily the organisation posting the job.

## Fictional data adaptation

| Course name | Local name |
|---|---|
| Anna | Nour |
| Leo | Adam |
| Mark | Karim |
| Tom | Omar |
| Sara | Sara |

Related application, interview and qualification identifiers, and the email address, were updated consistently. All other data, skill types, employer names, locations, scores and experience values follow the exercise. No explicit contract value is added to Job_DataAnalyst: the existential requirement is satisfied by an unnamed value under the open-world assumption.

## Reproduce in Protégé

1. Open the OWL file in Protégé Desktop.
2. Select HermiT and start the reasoner.
3. Inspect the inferred hierarchy and individuals.
4. Run the DL queries below, selecting Instances and Subclasses as appropriate.
5. Perform the temporary consistency tests on a copy and restore the baseline afterwards.

## Verification status

The generated OWL file was parsed and structurally checked. Expected entailments are course-derived and still require local HermiT verification.

## Reasoning Results — Recruitment

The following are expected entailments from the course, adapted to the renamed individuals. They are not an execution log from this generated ontology.

### Class classification

| Subclass | Superclass | Cause |
|---|---|---|
| SoftwareDeveloperJob | TechJob | ProgrammingSkill is a TechnicalSkill |
| SoftwareDeveloperJob | GraduateJob | BachelorDegree is a Degree |
| DataAnalystJob | TechJob | SQL and Python are technical skills |
| HRAssistantJob | NonTechnicalJob | Universal closure over Communication or English |
| InternalCandidate | Candidate | Intersection |
| InternalCandidate | Employee | Intersection |
| Recruiter | Employee | RecruitmentAgency is an Organisation |
| SeniorCandidate | Candidate | Intersection |
| JuniorCandidate | Candidate | Intersection |
| ShortlistedApplication | ActiveApplication | Membership in the active status enumeration |
| IrishJob | EuropeanJob | Nominal Ireland and location propagation chain |

### Individual classification

| Individual | Expected inferred types |
|---|---|
| Nour | SeniorCandidate, MultilingualPerson, DataScienceProfile, Postgraduate |
| Adam | JuniorCandidate |
| Omar | InternalCandidate |
| Karim | Employee, Interviewer |
| Sara | Recruiter, Interviewer |
| Job_BackendDev | IrishJob, EuropeanJob, TechJob, GraduateJob |
| Job_DataAnalyst | IrishJob, EuropeanJob, TechJob, RemoteJob |
| Job_HRAssistant | EuropeanJob, NonTechnicalJob |
| App_Nour_Backend | ShortlistedApplication, MultiStageApplication, ActiveApplication |
| App_Omar_Data | ActiveApplication |
| App_Adam_HR | ClosedApplication |
| Int_Nour_Tech | StrongInterview |
| Int_Adam_Phone | WeakInterview |

Protégé may display only the most specific classes. The other types are entailed through the hierarchy.

### Relationships

| Entailed relationship | Mechanism |
|---|---|
| Nour appliedTo Job_BackendDev; Adam appliedTo Job_HRAssistant; Omar appliedTo Job_DataAnalyst | hasSubmitted o forPosition |
| Nour and Omar appliedToOrganisation TechCorp; Adam appliedToOrganisation GreenRetail | appliedTo o postedBy |
| Dublin, Cork and Paris isLocatedIn Europe | Transitivity |
| Job_BackendDev and Job_DataAnalyst hasLocation Ireland and Europe | Recursive location chain |
| Job_HRAssistant hasLocation France and Europe | Recursive location chain |
| Omar isColleagueOf Karim | Symmetry |
| TechCorp posts Job_BackendDev and Job_DataAnalyst | Inverse of postedBy |
| Nour hasSubmitted App_Nour_Backend | Inverse of submittedBy |
| App_Nour_Backend hasInterview Int_Nour_Tech and Int_Nour_HR | Inverse of isInterviewFor |

No data analyst qualification is asserted or required by the DataAnalystJob class. Junior and senior candidates cannot overlap because yearsOfExperience is functional and the integer intervals do not intersect. The absence of a recorded fact is not a negative assertion.

## Consistency Tests — Recruitment

Expected outcomes from the original exercise. Use a separate copy of the OWL file for each experiment and restore the baseline after each. The final ontology contains no temporary test entities or assertions.

| Exercise | Temporary change | Expected outcome | Explanation |
|---|---|---|---|
| 4.3 | Remove `requiresSkill only (Communication or English)` from HRAssistantJob | Consistent; no longer inferred under NonTechnicalJob | Universal definition needs the closure axiom |
| 5.3 | Create ProbeInterview as subclass of StrongInterview and WeakInterview | Consistent; ProbeInterview equivalent to owl:Nothing | One functional score cannot be both >=80 and <50 |
| 5.4 | Add `App_Adam_HR hasStatus hired` alongside rejected | Inconsistent | Functional status and distinct enumeration members |
| 5.5 | Replace Int_Adam_Phone score 42 with integer 120 | Inconsistent | Restricted range 0..100 |
| 5.6a | Create GaeilgeSkill (LanguageSkill) and add `Adam hasSkill GaeilgeSkill` | Consistent; Adam not inferred multilingual | Different names need not mean different individuals |
| 5.6b | In addition, declare GaeilgeSkill different from EnglishSkill | Consistent; Adam inferred MultilingualPerson | Two distinct language values |
| 5.7a | Add `Job_BackendDev postedBy GreenRetail` alongside TechCorp | Consistent; TechCorp sameAs GreenRetail; both post all three jobs | Functional postedBy; no unique name assumption |
| 5.7b | In addition, declare TechCorp, GreenRetail and TalentHub different | Inconsistent | Equality required but prohibited |
| 5.8 | Add `TechCorp hasSubmitted App_Omar_Data` | Inconsistent | Person domain conflicts with Organisation; functional submittedBy also forces equality with Omar |

For 5.6, remove the temporary language individual, relation and distinctness assertion after both phases. For 5.7, remove the extra employer assertion and the temporary distinctness declaration after both phases. Do not remove the original six-status or six-location distinctness axioms.

## DL Queries — Recruitment

Use Manchester syntax in Protégé with HermiT active. Tick Instances and Subclasses (not only direct subclasses). If entities are displayed with `recruitment:` prefixes, use those prefixes or the editor's autocomplete. Expected named instances below are adapted from the course; actual reasoner execution is still required.

| # | Question | Manchester expression | Expected instances | Relevant subclasses |
|---|---|---|---|---|
| 1 | Who are the candidates? | `Candidate` | Nour, Adam, Omar | InternalCandidate, SeniorCandidate, JuniorCandidate |
| 2 | Who applied to TechCorp? | `appliedToOrganisation value TechCorp` | Nour, Omar | — |
| 3 | Which jobs are technical? | `TechJob` | Job_BackendDev, Job_DataAnalyst | SoftwareDeveloperJob, DataAnalystJob |
| 4 | Which jobs are in Ireland? | `JobPosting and hasLocation value Ireland` | Job_BackendDev, Job_DataAnalyst | — |
| 5 | Who can code in Java? | `Person and hasSkill some Java` | Nour, Karim | — |
| 6 | Which applications are still open? | `ActiveApplication` | App_Nour_Backend, App_Omar_Data | — |
| 7 | Who interviews? | `Interviewer` | Karim, Sara | — |
| 8 | Applications with a strong interview? | `Application and hasInterview some StrongInterview` | App_Nour_Backend | — |
| 9 | Remote jobs? | `RemoteJob` | Job_DataAnalyst | — |
| 10 | Applications with fewer than two interviews? | `Application and not MultiStageApplication` | None | — |

### Open-world experiment

Temporarily add `hasInterview max 1 Interview` to the Types of `App_Adam_HR`. Synchronize the reasoner and rerun query 10: Adam's application is now provably not a multi-stage application. Remove the added restriction afterwards. Missing interview records are not evidence that interviews cannot exist.
