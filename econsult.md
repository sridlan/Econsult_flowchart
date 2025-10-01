```mermaid
flowchart TD
    A[Econsult] -- Triage --> B(Does patient have
     immediate life 
     threatening condition?)
    B <--> F("`Acute Problem:

– Breathing problem (follow protocol, if available)
– Chest pain (follow protocol, if available)
– Severe stomach pain with fever
– Severe headache with fever or neck stiffness
– Skin infection (photo)
– Urine infection (sample)
– Sinusitis >10 days
– Conjunctivitis <2 years old
– Hearing loss <1 week
– Ear pain/infection
– Acute dizziness <1 week
– Acute constipation <2 weeks`")
    B -- Yes --> C["`Advise calling 999 or attending A&E. If patient says I’d rather speak to GP, say “no, we are not an urgent or emergency service, your condition sounds like it could be serious please call 999 or go immediately to A&E”`"]
    B -- No --> D[Fix it]
    D --> B
    D --> G[an <b>important</b> <a href='http://google.com'>link</a>]
    C --> E[End]
```