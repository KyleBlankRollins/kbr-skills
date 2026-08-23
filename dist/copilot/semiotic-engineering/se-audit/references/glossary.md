# Semiotic Engineering Glossary — bound to software artifacts

## Table of contents

- [Sign](#sign)
- [Meta-message](#meta-message)
- [Metacommunication](#metacommunication)
- [Communicability](#communicability)
- [Sign classes](#sign-classes)
- [Illocutionary force](#illocutionary-force)
- [Abduction](#abduction)
- [Persona / interpreter](#persona--interpreter)
- [Communicability contract](#communicability-contract)

---

## Sign

The basic unit of communication. In software, a sign is any element of the artifact's
surface that carries meaning to an interpreter: a function name, an error message, a
README paragraph, a config key, a return value, a loading spinner. Signs are the
evidence from which the meta-message is reconstructed.

## Meta-message

The overall message a software artifact communicates to its users about who they are,
what they want, and how they should interact with it. The meta-message is not the
artifact's stated purpose (what the README says) but the message actually reconstructed
from the artifact's signs. A gap between stated purpose and reconstructed meta-message
is a communicability problem.

## Metacommunication

Communication about communication. In Semiotic Engineering, metacommunication is the
designer's side of the conversation: the designer communicates to the user _through_
the artifact, and the artifact's signs are the designer's metacommunication — the
designer's message about how the user should interpret the system. A communicability
audit reconstructs this metacommunication from the artifact's signs.

## Communicability

The quality of the metacommunication: how well the artifact's signs convey the
designer's intended message to the user. High communicability means the user can
reconstruct the intended meta-message accurately from the available signs. Low
communicability means the signs produce contradictions, absences, or ambiguities that
prevent accurate reconstruction.

## Sign classes

Three channels through which software communicates:

- **Metalinguistic signs:** the artifact talking about itself — README, docs, error
  messages, `--help`, changelog, deprecation warnings, tutorials.
- **Static signs:** the artifact's structure — public API surface, names, types,
  directory layout, config schema, exported constants.
- **Dynamic signs:** the artifact's behavior — runtime state transitions, return
  values, error paths, side effects, response codes, loading states.

## Illocutionary force

What a sign _does_ by being uttered, beyond its literal content. In software:

- **Assertive:** stating a fact ("This function returns the user's email.")
- **Directive:** telling the user to do something ("Call `init()` before use.")
- **Commissive:** committing to future behavior ("This parameter is deprecated.")
- **Expressive:** expressing attitude ("Unexpected error occurred.")
- **Declarative:** changing the world by saying it ("Config not found; using defaults.")

A sign whose illocutionary force is unclear or mismatched with its content is a
communicability problem (underdetermination).

## Abduction

The process by which a user forms a hypothesis about the meaning of a sign based on
available evidence and prior conventions. In communicability analysis, abduction is
the step where the auditor identifies the _wrong-but-best model_ — the most reasonable
incorrect conclusion a user could draw from the available signs. Abduction risks are
findings because they predict where users will develop persistent misunderstandings.

## Persona / interpreter

The named user role _as whom_ the inspection is performed. The persona defines the
expertise level, conventions already held, and goal that shape how signs are
interpreted. A finding is valid only for the persona that produced it. Different
personas may produce different findings from the same artifact.

## Communicability contract

An explicit specification of the intended meta-message a software artifact should
communicate. It records the assumed interpreter, the intended meta-message, the reply
language the user must learn, per-sign-class commitments, and known ambiguities. The
contract serves as the oracle for `se-audit`: the audit compares the reconstructed
meta-message against the contract to find gaps. `se-design` produces this contract.
