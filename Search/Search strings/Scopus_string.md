TITLE-ABS-KEY (
    "backlog prioritiz*"
    OR "backlog prioritis*"
    OR "requirement* prioritiz*"
    OR "requirement* prioritis*"
    OR "requirement* ranking"
    OR "feature prioritiz*"
    OR "feature prioritis*"
    OR "user stor* prioritiz*"
    OR "user stor* prioritis*"
)

AND

TITLE-ABS-KEY (
    "software engineering"
    OR "requirements engineering"
    OR "software development"
    OR "software requirement*"
    OR "agile software"
    OR "agile development"
    OR "product backlog"
    OR "software backlog"
    OR "software product management"
    OR "software release planning"
)

AND

TITLE-ABS-KEY (
    "artificial intelligence"
    OR "computational intelligence"
    OR "machine learning"
    OR "neural network*"
    OR "deep learning"
    OR "evolutionary computation"
    OR "evolutionary algorithm*"
    OR "genetic algorithm*"
    OR "swarm intelligence"
    OR "particle swarm"
    OR "ant colony"
    OR "artificial immune system*"
    OR "fuzzy"
    OR "neuro-fuzzy"
    OR "ANFIS"
    OR "symbolic AI"
    OR "expert system*"
    OR "knowledge-based system*"
    OR "probabilistic"
    OR "Bayesian"
    OR "language model*"
    OR "generative AI"
    OR "reinforcement learning"
    OR "metaheuristic*"
    OR "learning to rank"
    OR "natural language processing"
    OR "search-based software engineering"
)

AND PUBYEAR > 2009

AND (
    LIMIT-TO (DOCTYPE, "ar")
    OR LIMIT-TO (DOCTYPE, "cp")
)

AND LIMIT-TO (LANGUAGE, "English")