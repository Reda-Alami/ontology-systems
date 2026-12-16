# TP1 — Bank Ontology

An OWL 2 banking ontology developed in Protégé with the HermiT reasoner. The lab covers class hierarchies, disjointness, object and data properties, property chains, restrictions, defined classes, individual classification and consistency testing.

Ontology IRI: `http://www.example.org/ontologies/bank`

The fictional individuals are adapted from the course exercise: Alice → Salma, Bob → Youssef, Carol → Ghita, Dan → Hamza, Ana → Imane. Corresponding financial-product identifiers are renamed consistently.

## Reproduce in Protégé

1. Open the OWL file in Protégé Desktop.
2. Select HermiT and start the reasoner.
3. Inspect the inferred hierarchy and individuals.
4. Run the DL queries below, selecting Instances and Subclasses as appropriate.
5. Perform the temporary consistency tests on a copy and restore the baseline afterwards.

## Final file note

The supplied `BankOntology(1).owl` has 49 named classes (34 primitive and 15 defined), 22 object properties, 7 datatype properties and 26 named individuals. The repository copy changes only the datatype of `SalmaCurrent`'s account number from `rdf:langString` to `xsd:string` to match the property's declared range. The source attachment is unchanged. Imane's recorded age is 27; it is retained and still satisfies Adult. Youssef's age is 52. No temporary test entities remain.

[Original practical session](https://github.com/bilalox-billy/euromed-graph-course/blob/main/session_7/TP/Practical%20Session%201%20Bank%20Ontology%20in%20Prot%C3%A9g%C3%A9.md).

## Reasoning Results

The student reported completing the classification and realisation checks. The following are the expected entailments from the course, adapted to the local names. These are not machine-exported logs.

### Class classification

| Subclass | Superclass |
|---|---|
| Borrower | Customer |
| MortgageHolder | Borrower |
| MortgageHolder | Adult |
| CorporateCustomer | Customer |
| PremiumCustomer | Customer |
| HighRiskCustomer | Customer |
| Mortgage | SecuredLoan |
| CarLoan | SecuredLoan |
| PersonalLoan | UnsecuredLoan |
| PremiumPackage | CreditPackage |
| PremiumPackage | ComprehensivePackage |
| StudentPackage | NoCreditPackage (after closure axiom) |

### Individual classification

| Individual | Inferred types |
|---|---|
| Salma | MortgageHolder, Borrower, Customer, Adult |
| Youssef | PremiumCustomer, Adult |
| Ghita | HighRiskCustomer, Adult |
| Acme | CorporateCustomer |
| Hamza | Employee, Adult |
| Imane | Adult |
| SalmaCurrent, AcmeAccount, JointSavings | EuroAccount |

### Selected inferred relationships

- GlobalBank hasSubsidiary EuroInvest (transitivity).
- Imane isJointHolderWith Salma (symmetry).
- SalmaCurrent isHeldBy Salma (inverse and subproperty).
- SalmaCurrent hasLinkedCard SalmaDebit (inverse).
- Salma, Youssef and Acme are customers of GlobalBank; Ghita is a customer of EuroBank (property chain).

The lack of a recorded product does not imply non-customer status under the Open World Assumption.

## Consistency Tests

The student reported completing the following tests. The table records expected outcomes and reproducible test changes; it is not an automated execution log. Restore the original ontology after each test.

| Exercise | Temporary change | Expected result |
|---|---|---|
| 5.3 | Create ProbeAccount as subclass of CurrentAccount and SavingsAccount | Unsatisfiable class; ontology consistent |
| 5.4 | NorthBranch holdsProduct JointSavings | Inconsistent (Branch and Party disjoint) |
| 5.5 | SalmaCurrent managedAt NorthBranch in addition to CentralBranch | Inconsistent (functional property, distinct branches) |
| 5.6 | Create CityBranch and assert AcmeAccount managedAt CityBranch | Consistent; CityBranch sameAs CentralBranch |
| 5.7 | Create Aya (Person, age 16) and AyaLoan (PersonalLoan, issuedBy GlobalBank); assert Aya hasLoan AyaLoan | Inconsistent (adult loan rule and functional age) |
| 5.8a | BadLoan (PersonalLoan) isSecuredBy Car7 (Vehicle) | Inconsistent (max 0 Asset) |
| 5.8b | Youssef hasRiskLevel highRisk in addition to lowRisk | Inconsistent (functional property and disjoint risk classes) |

### Additional classification checks

- Removing account/product disjointness temporarily prevents the inference PremiumPackage subclassOf ComprehensivePackage. Restore the disjointness axioms.
- Adding the closure axiom to StudentPackage permits classification under NoCreditPackage. Keep this axiom in the final ontology.

## DL Queries

Manchester syntax; select Instances and Subclasses as appropriate. Results below follow the course expectations adapted to the renamed entities; all nine queries were reported completed by the student. No independent reasoner execution was performed for this documentation.

### Query 1

```text
bank:Customer
```

Instances: Salma, Youssef, Ghita, Acme.

Relevant subclasses: Borrower, MortgageHolder, CorporateCustomer, PremiumCustomer, HighRiskCustomer.

### Query 2

```text
bank:Person and bank:isCustomerOf value bank:GlobalBank
```

Instances: Salma, Youssef.

### Query 3

```text
bank:isCustomerOf value bank:EuroBank
```

Instances: Ghita.

### Query 4

```text
bank:Account and bank:hasBalance some xsd:decimal[>= 10000.0]
```

Instances: YoussefSavings, AcmeAccount, JointSavings.

### Query 5

```text
bank:Loan and bank:isSecuredBy some bank:RealEstate
```

Instances: SalmaMortgage.

Relevant subclasses: Mortgage.

### Query 6

```text
bank:Organisation and bank:hasSubsidiary value bank:EuroInvest
```

Instances: EuroBank, GlobalBank.

### Query 7

```text
bank:Transaction and bank:involvesAccount value bank:YoussefSavings
```

Instances: Tx1.

### Query 8

```text
bank:Adult and not bank:Customer
```

Instances: None.

### Query 9

```text
bank:BankingPackage and bank:includesProduct some bank:CreditCard
```

Instances: None.

Relevant subclasses: PremiumPackage.

### Open-world test

Temporarily assert `bank:holdsProduct max 0 bank:FinancialProduct` as a type of Hamza. Query 8 then returns Hamza. Remove the temporary type and synchronize HermiT.
