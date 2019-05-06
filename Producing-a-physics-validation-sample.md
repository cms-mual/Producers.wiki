10_5_0 for UltraLegacy 2017:

https://twiki.cern.ch/twiki/bin/view/CMSPublic/SWGuideFastSimulationExamples#Standard_recipes

https://github.com/cms-sw/cmssw/blob/CMSSW_10_5_X/Configuration/AlCa/python/autoCond.py


https://docs.google.com/document/d/1eqyGJUxatjuQhII8ySh6-h5a1Me0fhP5hL5ezpkv_ag/edit#heading=h.89lqp89segq0


Phys Validation:

Potential Samples:

/SingleMuon/Run2017A-ZMu-PromptReco-v2/RAW-RECO
/SingleMuon/Run2017A-ZMu-PromptReco-v3/RAW-RECO

/SingleMuon/Run2017B-ZMu-12Sep2017-v1/RAW-RECO
/SingleMuon/Run2017B-ZMu-17Nov2017-v1/RAW-RECO
/SingleMuon/Run2017B-ZMu-PromptReco-v1/RAW-RECO
/SingleMuon/Run2017B-ZMu-PromptReco-v2/RAW-RECO

/SingleMuon/Run2017C-ZMu-12Sep2017-v1/RAW-RECO
/SingleMuon/Run2017C-ZMu-17Nov2017-v1/RAW-RECO
/SingleMuon/Run2017C-ZMu-PromptReco-v1/RAW-RECO
/SingleMuon/Run2017C-ZMu-PromptReco-v2/RAW-RECO
/SingleMuon/Run2017C-ZMu-PromptReco-v3/RAW-RECO

/SingleMuon/Run2017D-ZMu-17Nov2017-v1/RAW-RECO
/SingleMuon/Run2017D-ZMu-PromptReco-v1/RAW-RECO

/SingleMuon/Run2017E-ZMu-17Nov2017-v1/RAW-RECO
/SingleMuon/Run2017E-ZMu-PromptReco-v1/RAW-RECO

/SingleMuon/Run2017F-ZMu-09May2018-v1/RAW-RECO
/SingleMuon/Run2017F-ZMu-17Nov2017-v1/RAW-RECO
/SingleMuon/Run2017F-ZMu-PromptReco-v1/RAW-RECO

/SingleMuon/Run2017G-ZMu-17Nov2017-v1/RAW-RECO
/SingleMuon/Run2017G-ZMu-PromptReco-v1/RAW-RECO

/SingleMuon/Run2017H-ZMu-17Nov2017-v1/RAW-RECO
/SingleMuon/Run2017H-ZMu-17Nov2017-v2/RAW-RECO
/SingleMuon/Run2017H-ZMu-PromptReco-v1/RAW-RECO


sample file: 
root://cms-xrd-global.cern.ch//store/data/Run2017B/SingleMuon/RAW-RECO/ZMu-17Nov2017-v1/70000/0C3D1798-32D7-E711-9B11-0CC47A1DF808.root

Vanilla:
Run1:
GT: 105X_dataRun2_trackerAlignment2017_v1
No custom db
Cert_297099-300817_13TeV_EOY2017ReReco_Collisions17_JSON_MuonPhys.txt
+
/SingleMuon/Run2017B-ZMu-17Nov2017-v1/RAW-RECO

Hmm, so crab submit: 

Server answered with: Invalid input parameter
Reason is: ERROR: CMSSW_10_5_0 on slc6_amd64_gcc700 is not among supported releases; Use config.JobType.allowUndistributedCMSSW = True if you are sure of what you are doing

"config.JobType.allowUndistributedCMSSW" allows jobs to be submitted with CMSSW bases not supported at all sites. So I am trying it out.  
