# Knowledge Representation System - Assignment 4

## Student Information

- **Name:** Abigail Waihenya
- **Registration Number:** 669841
- **Course:** Business Intelligence / AI Fundamentals
- **Assignment:** Assignment 4 - Knowledge Representation

## Project Overview

This knowledge representation system models family relationships and employment information using facts (subject-relation-object triples) and inference rules. It demonstrates how AI systems can store structured knowledge and derive new information through logical reasoning.

## What is Knowledge Representation?

Knowledge representation is a fundamental AI concept that involves:

- Encoding knowledge in machine-readable formats
- Using structured facts (triples: subject, relation, object)
- Defining logical rules for inference
- Building systems that can reason and answer queries

## Implementation Details

### My Knowledge Base

**Base Facts (6 total):**

1. ("John", "father_of", "Michael")
2. ("Mary", "mother_of", "Michael")
3. ("Michael", "brother_of", "Sarah")
4. ("Sarah", "works_at", "Kenya_Hospital")
5. ("Kenya_Hospital", "located_in", "Nairobi")
6. ("Michael", "studies_at", "University_of_Nairobi") ← **My Original Addition**

**Inference Rules (5 total):**

1. IF (X, "father_of", Y) THEN (Y, "child_of", X)
2. IF (X, "mother_of", Y) THEN (Y, "child_of", X)
3. IF (X, "brother_of", Y) THEN (Y, "sibling_of", X)
4. IF (X, "works_at", Y) THEN (X, "employee_of", Y)
5. IF (X, "studies_at", Y) THEN (X, "student_at", Y) ← **My Original Addition**

### System Components

- **KnowledgeGraph class**: Stores facts and rules
- **Inference engine**: Applies rules to derive new facts
- **Query system**: Retrieves specific information
- **Family/Employment domain**: Real-world knowledge modeling

## How to Run

### Requirements

- Python 3.8 or higher
- Jupyter Notebook or VS Code with Jupyter extension

### Steps

1. Open `knowledge_representation.ipynb`
2. Select Python kernel (Python 3.x)
3. Run all cells (Kernel → Restart & Run All)
4. View the inference process and results

### Expected Output

The system will display:

- All base facts added
- Inference rules defined
- New facts derived through reasoning
- Complete knowledge base listing
- Query results demonstrating knowledge retrieval

## Sample Output

ASSIGNMENT 4: KNOWLEDGE REPRESENTATIO

=== ADDING FACTS ===
FACT: (John, father_of, Michael)
FACT: (Mary, mother_of, Michael)
FACT: (Michael, brother_of, Sarah)
FACT: (Sarah, works_at, Kenya_Hospital)
FACT: (Kenya_Hospital, located_in, Nairobi)
FACT: (Michael, studies_at, University_of_Nairobi)

=== ADDING RULES ===
RULE: IF <lambda> THEN infer
RULE: IF <lambda> THEN infer
RULE: IF <lambda> THEN infer
RULE: IF <lambda> THEN infer
RULE: IF <lambda> THEN infer

=== INFERENCE START ===
FROM: (John, father_of, Michael)
INFER: (Michael, child_of, John)

FROM: (Mary, mother_of, Michael)
INFER: (Michael, child_of, Mary)

FROM: (Michael, brother_of, Sarah)
INFER: (Sarah, sibling_of, Michael)

FROM: (Sarah, works_at, Kenya_Hospital)
INFER: (Sarah, employee_of, Kenya_Hospital)

FROM: (Michael, studies_at, University_of_Nairobi)
INFER: (Michael, student_at, University_of_Nairobi)

=== ALL FACTS ===

    (John, father_of, Michael)

    (Kenya_Hospital, located_in, Nairobi)

    (Mary, mother_of, Michael)

    (Michael, brother_of, Sarah)

    (Michael, child_of, John)

    (Michael, child_of, Mary)

    (Michael, student_at, University_of_Nairobi)

    (Michael, studies_at, University_of_Nairobi)

    (Sarah, employee_of, Kenya_Hospital)

    (Sarah, sibling_of, Michael)

    (Sarah, works_at, Kenya_Hospital)

=== QUERIES ===
QUERY: subject=None, relation=child_of, object=None
FOUND: 2
(Michael, child_of, John)
(Michael, child_of, Mary)

QUERY: subject=Sarah, relation=works_at, object=None
FOUND: 1
(Sarah, works_at, Kenya_Hospital)

QUERY: subject=None, relation=sibling_of, object=None
FOUND: 1
(Sarah, sibling_of, Michael)

QUERY: subject=None, relation=employee_of, object=None
FOUND: 1
(Sarah, employee_of, Kenya_Hospital)

QUERY: subject=None, relation=student_at, object=None
FOUND: 1
(Michael, student_at, University_of_Nairobi)

TOTAL FACTS: 11
BASE FACTS: 6
INFERRED FACTS: 5

ASSIGNMENT 4 COMPLETE

## Learning Outcomes

1. Practical implementation of knowledge representation systems
2. Modeling real-world relationships (family, employment, education)
3. Designing and applying logical inference rules
4. Building query systems for knowledge retrieval
5. Understanding how AI systems store and reason with knowledge

## Files

- `knowledge_representation.ipynb` - Complete implementation
- `README.md` - This documentation file

## Note on Output Display

The output may appear truncated in some preview environments but shows completely when the notebook is executed in Jupyter or downloaded.
