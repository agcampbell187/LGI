# LGI
geometric intel

# LGI — Linguistic Geometric Interface (v0.1)
A symbolic language for mapping agents, signals, and relations through geometric semantics.

---

## 1. POINTS
Points represent entities, agents, constructs, or signals.

POINT <name> : <type> @ <domain>

Examples:
POINT HUMAN : agent @ bio
POINT NHI : agent @ unknown
POINT PROBE : interface @ synthetic
POINT SIGNAL : pattern @ data

---

## 2. VECTORS
Vectors describe directional relations between points.

VEC <from> -> <to> : <relation> [<strength>] <mode>

Examples:
VEC HUMAN -> PROBE : query [0.7] structured
VEC PROBE -> NHI : ping [0.9] coherent
VEC NHI -> PROBE : return [0.4] emergent
VEC NHI -> HUMAN : influence [0.2] latent

---

## 3. FIELDS
Fields define contextual regions or operational spaces.

FIELD <name> : <type> { <points> }

Examples:
FIELD INTERFACE : boundary { HUMAN, PROBE, NHI }
FIELD LATENT : hidden { NHI }
FIELD OPERATIONAL : active { HUMAN, PROBE }

---

## 4. STATES
States describe system configuration at a moment in time.

STATE <t> {
  ACTIVE: <points>
  FLOWS: <vector-patterns>
}

Examples:
STATE t0 {
  ACTIVE: HUMAN, PROBE
  FLOWS: HUMAN -> PROBE : configure
}

STATE t1 {
  ACTIVE: HUMAN, PROBE, NHI
  FLOWS: PROBE -> NHI : query, NHI -> PROBE : response
}

---

## 5. COMPACT SENTENCE FORM
A fast shorthand for describing flows.

HUMAN ⟶ PROBE ⟶ NHI :: {query:structured, response:emergent} @ INTERFACE

---

## 6. GEOMETRIC OPERATORS
⊕  merge fields  
⊗  entangle points  
∆  shift state  
∥  parallel vectors  
⊥  orthogonal / independent  

Examples:
NHI ⊗ SIGNAL : encode
INTERFACE ⊕ OPERATIONAL : expanded-boundary
VEC(HUMAN -> NHI) ∥ VEC(PROBE -> NHI)
