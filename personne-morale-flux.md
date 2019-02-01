package com.socgen.digital.agence.vision.service;

import java.math.BigDecimal;
import java.time.Instant;
import java.time.LocalDate;
import java.time.Period;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Calendar;
import java.util.Date;
import java.util.List;
import java.util.stream.Collectors;

import javax.ws.rs.core.Response;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

import com.google.gson.Gson;
import com.socgen.digital.agence.context.model.UserContext.Client;
import com.socgen.digital.agence.context.support.SDAContextManager;
import com.socgen.digital.agence.vision.constants.ApplicationConstants;
import com.socgen.digital.agence.vision.constants.UrlsConstants;
import com.socgen.digital.agence.vision.dto.personneMoraleFlux.FluxChart;
import com.socgen.digital.agence.vision.dto.personneMoraleFlux.FluxCrediteursDto;
import com.socgen.digital.agence.vision.dto.personneMoraleFlux.FluxDebiteursDto;
import com.socgen.digital.agence.vision.dto.personneMoraleFlux.PersonneMoraleFluxDto;
import com.socgen.digital.agence.vision.exception.AppelExterneException;
import com.socgen.digital.agence.vision.helper.ServiceHelper;
import com.socgen.digital.agence.vision.model.historiqueFlux.HistoriqueFluxOdt;
import com.socgen.digital.agence.vision.model.historiqueFlux.ListeHistoriqueFlux;
import com.socgen.digital.agence.vision.model.historiqueFlux.Mouvements;
import com.socgen.digital.agence.vision.utils.DateUtils;
import com.socgen.logger.DgaLogger;

@Service
public class PersonneMoraleFluxService extends javax.ws.rs.core.Application {

	private static final DgaLogger logger = DgaLogger.create(PersonneMoraleFluxService.class);

	@Value("${ssop.root:}")
	private String ssopRoute;

	@Autowired
	private ServiceHelper serviceHelper;

	final static String url = UrlsConstants.VISON_CLIENT_URL_HISTORIQUE_FLUX;

	public PersonneMoraleFluxDto recupererFlux(String listeCompteCourant) {
		logger.info("PersonneMoraleFluxDto recupererFlux(String listeCompteCourant)"); 
		final Client currentContext = SDAContextManager.current().getClient();
		
		BigDecimal totalMouvementCrediteur = BigDecimal.ZERO;
		BigDecimal totalMouvementDebiteur = BigDecimal.ZERO; 
		StringBuilder  stringBuilderRubrique = new StringBuilder();

		String dateDebutAnnuel = DateUtils.recupererDateDebutAndFinFluxAnnuelToString(ApplicationConstants.DATE_DEBUT_HISTORIQUE_FLUX);
		String dateFinAnnuel = DateUtils.recupererDateDebutAndFinFluxAnnuelToString(ApplicationConstants.DATE_FIN_HISTORIQUE_FLUX);
		String isSerieConsolide = ApplicationConstants.SERIE_CONSOLIDE;
		
		List<String> listeRubriques = Arrays.asList("3", "5", "4", "503", "1", "2", "105", "106", "107", "108", "109", "603", "604");
		String	listeRubriqueParam =  stringBuilderRubrique.append("listRubrique=").append(listeRubriques.stream().collect(Collectors.joining("&listRubrique="))).toString();
		
		String	listeCompteCourantParam = urlParamComptesCourants(listeCompteCourant); 
	
		String uri = ssopRoute + String.format(url, dateDebutAnnuel, dateFinAnnuel, listeRubriqueParam, isSerieConsolide, listeCompteCourantParam);
		
		PersonneMoraleFluxDto flux = new PersonneMoraleFluxDto();
		
		Response responsePersonneMoraleFlux;
		try {
			responsePersonneMoraleFlux = serviceHelper.getClientSMD(uri).get();
		} catch (AppelExterneException e) {
			flux.setErreurService(Boolean.TRUE);
			logger.info("PersonneMoraleFluxDto recupererFlux(String listeCompteCourant) fin");
			return flux;
		}

		if (responsePersonneMoraleFlux == null) {
			logger.error(ApplicationConstants.ERREUR_TECHNIQUE_RETOUR_NULL);
			flux.setErreurService(Boolean.TRUE);
			logger.info("PersonneMoraleFluxDto recupererFlux(String listeCompteCourant) fin");
			return flux;
		}

		if(Response.Status.NOT_FOUND.getStatusCode() == responsePersonneMoraleFlux.getStatus()) {
			flux.setAucunFlux(true);
			logger.info("PersonneMoraleFluxDto recupererFlux(String listeCompteCourant) fin");
			return flux;			
		}
		
		if (Response.Status.OK.getStatusCode() == responsePersonneMoraleFlux.getStatus()) {
			Gson gson = new Gson();
			String json = "[ { \"identifiantCompte\": { \"banque\": \"10228\", \"agence\": \"02645\", \"classement\": \"100056\", \"serie\": \"002\", \"sousCompte\": \"00\", \"idCompte\": \"102280264510005600200\" }, \"listhistoriqueFlux\": [ { \"identifiantRubrique\": 1, \"mouvements\": [ { \"dateReference\": 1525039200000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1522360800000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1519772400000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1517266800000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 } ] }, { \"identifiantRubrique\": 2, \"mouvements\": [ { \"dateReference\": 1525039200000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1522360800000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1519772400000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1517266800000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 } ] }, { \"identifiantRubrique\": 3, \"mouvements\": [ { \"dateReference\": 1525039200000, \"outRMntMvt\": 2307.8, \"outRNbMvt\": 2 }, { \"dateReference\": 1522360800000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1519772400000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1517266800000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 } ] }, { \"identifiantRubrique\": 4, \"mouvements\": [ { \"dateReference\": 1525039200000, \"outRMntMvt\": 1292.7, \"outRNbMvt\": 3 }, { \"dateReference\": 1522360800000, \"outRMntMvt\": 1206.06, \"outRNbMvt\": 4 }, { \"dateReference\": 1519772400000, \"outRMntMvt\": 1219.26, \"outRNbMvt\": 3 }, { \"dateReference\": 1517266800000, \"outRMntMvt\": 1397.82, \"outRNbMvt\": 4 } ] }, { \"identifiantRubrique\": 105, \"mouvements\": [ { \"dateReference\": 1525039200000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1522360800000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1519772400000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1517266800000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 } ] }, { \"identifiantRubrique\": 106, \"mouvements\": [ { \"dateReference\": 1525039200000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1522360800000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1519772400000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1517266800000, \"outRMntMvt\": 87228.2, \"outRNbMvt\": 3 } ] }, { \"identifiantRubrique\": 604, \"mouvements\": [ { \"dateReference\": 1525039200000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1522360800000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1519772400000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1517266800000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 } ] } ] }, { \"identifiantCompte\": { \"banque\": \"10228\", \"agence\": \"02645\", \"classement\": \"100064\", \"serie\": \"002\", \"sousCompte\": \"00\", \"idCompte\": \"102280264510006400200\" }, \"listhistoriqueFlux\": [ { \"identifiantRubrique\": 1, \"mouvements\": [ { \"dateReference\": 1525039200000, \"outRMntMvt\": 268546.57, \"outRNbMvt\": 12 }, { \"dateReference\": 1522360800000, \"outRMntMvt\": 197086.92, \"outRNbMvt\": 10 }, { \"dateReference\": 1519772400000, \"outRMntMvt\": 84549.04, \"outRNbMvt\": 11 }, { \"dateReference\": 1517266800000, \"outRMntMvt\": 419411.09, \"outRNbMvt\": 13 } ] }, { \"identifiantRubrique\": 2, \"mouvements\": [ { \"dateReference\": 1525039200000, \"outRMntMvt\": 2939.16, \"outRNbMvt\": 1 }, { \"dateReference\": 1522360800000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1519772400000, \"outRMntMvt\": 3725.51, \"outRNbMvt\": 1 }, { \"dateReference\": 1517266800000, \"outRMntMvt\": 2837.04, \"outRNbMvt\": 1 } ] }, { \"identifiantRubrique\": 3, \"mouvements\": [ { \"dateReference\": 1525039200000, \"outRMntMvt\": 532621.26, \"outRNbMvt\": 75 }, { \"dateReference\": 1522360800000, \"outRMntMvt\": 660071.16, \"outRNbMvt\": 59 }, { \"dateReference\": 1519772400000, \"outRMntMvt\": 445448.3, \"outRNbMvt\": 58 }, { \"dateReference\": 1517266800000, \"outRMntMvt\": 544316.29, \"outRNbMvt\": 82 } ] }, { \"identifiantRubrique\": 4, \"mouvements\": [ { \"dateReference\": 1525039200000, \"outRMntMvt\": 372715.96, \"outRNbMvt\": 28 }, { \"dateReference\": 1522360800000, \"outRMntMvt\": 216856.16, \"outRNbMvt\": 16 }, { \"dateReference\": 1519772400000, \"outRMntMvt\": 282421.79, \"outRNbMvt\": 24 }, { \"dateReference\": 1517266800000, \"outRMntMvt\": 346494.26, \"outRNbMvt\": 27 } ] }, { \"identifiantRubrique\": 5, \"mouvements\": [ { \"dateReference\": 1525039200000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1522360800000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1519772400000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1517266800000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 } ] }, { \"identifiantRubrique\": 105, \"mouvements\": [ { \"dateReference\": 1525039200000, \"outRMntMvt\": 312628.66, \"outRNbMvt\": 27 }, { \"dateReference\": 1522360800000, \"outRMntMvt\": 381268.57, \"outRNbMvt\": 26 }, { \"dateReference\": 1519772400000, \"outRMntMvt\": 297478.82, \"outRNbMvt\": 26 }, { \"dateReference\": 1517266800000, \"outRMntMvt\": 434423.88, \"outRNbMvt\": 25 } ] }, { \"identifiantRubrique\": 106, \"mouvements\": [ { \"dateReference\": 1525039200000, \"outRMntMvt\": 208245.5, \"outRNbMvt\": 8 }, { \"dateReference\": 1522360800000, \"outRMntMvt\": 316311.75, \"outRNbMvt\": 11 }, { \"dateReference\": 1519772400000, \"outRMntMvt\": 153957.39, \"outRNbMvt\": 7 }, { \"dateReference\": 1517266800000, \"outRMntMvt\": 260904.34, \"outRNbMvt\": 9 } ] }, { \"identifiantRubrique\": 107, \"mouvements\": [ { \"dateReference\": 1525039200000, \"outRMntMvt\": 24593.07, \"outRNbMvt\": 6 }, { \"dateReference\": 1522360800000, \"outRMntMvt\": 16080.42, \"outRNbMvt\": 8 }, { \"dateReference\": 1519772400000, \"outRMntMvt\": 21601.48, \"outRNbMvt\": 9 }, { \"dateReference\": 1517266800000, \"outRMntMvt\": 11372.38, \"outRNbMvt\": 5 } ] }, { \"identifiantRubrique\": 108, \"mouvements\": [ { \"dateReference\": 1525039200000, \"outRMntMvt\": 29600, \"outRNbMvt\": 9 }, { \"dateReference\": 1522360800000, \"outRMntMvt\": 20050, \"outRNbMvt\": 7 }, { \"dateReference\": 1519772400000, \"outRMntMvt\": 13570, \"outRNbMvt\": 9 }, { \"dateReference\": 1517266800000, \"outRMntMvt\": 21600, \"outRNbMvt\": 8 } ] }, { \"identifiantRubrique\": 603, \"mouvements\": [ { \"dateReference\": 1525039200000, \"outRMntMvt\": 548799.76, \"outRNbMvt\": 19 }, { \"dateReference\": 1522360800000, \"outRMntMvt\": 236478.29, \"outRNbMvt\": 15 }, { \"dateReference\": 1519772400000, \"outRMntMvt\": 318208.18, \"outRNbMvt\": 13 }, { \"dateReference\": 1517266800000, \"outRMntMvt\": 870778.48, \"outRNbMvt\": 23 } ] }, { \"identifiantRubrique\": 604, \"mouvements\": [ { \"dateReference\": 1525039200000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1522360800000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 }, { \"dateReference\": 1519772400000, \"outRMntMvt\": 3148.97, \"outRNbMvt\": 1 }, { \"dateReference\": 1517266800000, \"outRMntMvt\": 0, \"outRNbMvt\": 0 } ] } ] } ]";
			HistoriqueFluxOdt[] historiqueFluxAnuelle  = gson.fromJson(json , HistoriqueFluxOdt[].class);
			// HistoriqueFluxOdt[] historiqueFluxAnuelle = responsePersonneMoraleFlux.readEntity(HistoriqueFluxOdt[].class); 
			HistoriqueFluxOdt[] historiqueFluxTrimestrel = null;
			if(historiqueFluxAnuelle != null){
				historiqueFluxTrimestrel = new HistoriqueFluxOdt[historiqueFluxAnuelle.length];
				System.arraycopy(historiqueFluxAnuelle, 0, historiqueFluxTrimestrel, 0, historiqueFluxAnuelle.length);
			}
			
			//
			
			
			logger.info("PersonneMoraleFluxDto recupererFlux(String listeCompteCourant) retour historique flux : " + gson.toJson(historiqueFluxAnuelle));
			
			BigDecimal totalTousComptesVrmtEmisTaxes = BigDecimal.ZERO;
			BigDecimal totalTousComptesRetraitsAchatsCB = BigDecimal.ZERO;
			BigDecimal totalTousComptesPrelevtTipTeleregt = BigDecimal.ZERO;
			BigDecimal totalTousComptesFluxImport = BigDecimal.ZERO;
			BigDecimal totalTousComptesEffetsDomicilies = BigDecimal.ZERO;
			BigDecimal totalTousComptesChequesEmis = BigDecimal.ZERO;
			BigDecimal totalTousComptesRemisesCheques = BigDecimal.ZERO;
			BigDecimal totalTousComptesVrmtRecus = BigDecimal.ZERO;
			BigDecimal totalTousComptesRemisesPrlvtTipTelereglt = BigDecimal.ZERO;
			BigDecimal totalTousComptesVrstEspeces = BigDecimal.ZERO;
			BigDecimal totalTousComptesRemisesCB = BigDecimal.ZERO;
			BigDecimal totalTousComptesEffetsCessDaily = BigDecimal.ZERO;
			BigDecimal totalTousComptesFluxExport = BigDecimal.ZERO;
				if (historiqueFluxTrimestrel != null) {
					FluxCrediteursDto fluxCrediteurs = new FluxCrediteursDto();
					FluxDebiteursDto fluxDebiteurs = new FluxDebiteursDto();
					//
					List<FluxChart> fluxAnnuel= null;
					//TODO Traitement annuel 
					
					
					
					//
					flux.setAucunFlux(false);
					for(HistoriqueFluxOdt historiqueFulxPM : historiqueFluxTrimestrel){
						
						totalMouvementDebiteur = totalMouvementDebiteur.add(totaleParCategorie(ApplicationConstants.TYPE_MOUVEMENT_DEBITEUR, historiqueFulxPM.getListhistoriqueFlux()));
						totalMouvementCrediteur = totalMouvementCrediteur.add(totaleParCategorie(ApplicationConstants.TYPE_MOUVEMENT_CREDITEUR, historiqueFulxPM.getListhistoriqueFlux()));

						for(ListeHistoriqueFlux listHistoriqueCompte : historiqueFulxPM.getListhistoriqueFlux()) {
							if(listHistoriqueCompte != null) {
								int asInt = Integer.parseInt(listHistoriqueCompte.getIdentifiantRubrique());
								switch(asInt){
									case 3:
										totalTousComptesVrmtEmisTaxes = totalTousComptesVrmtEmisTaxes.add(calculeTotalRubriqueCompte(listHistoriqueCompte));
										fluxDebiteurs.setVrmtEmisTaxes(tauxParRubrique(totalTousComptesVrmtEmisTaxes, totalMouvementDebiteur));
										break;
									case 5:
										totalTousComptesRetraitsAchatsCB = totalTousComptesRetraitsAchatsCB.add(calculeTotalRubriqueCompte(listHistoriqueCompte));
										fluxDebiteurs.setRetraitsAchatsCB(tauxParRubrique(totalTousComptesRetraitsAchatsCB, totalMouvementDebiteur));
										break;
									case 4:
										totalTousComptesPrelevtTipTeleregt = totalTousComptesPrelevtTipTeleregt.add(calculeTotalRubriqueCompte(listHistoriqueCompte));
										fluxDebiteurs.setPrelevtTipTeleregt(tauxParRubrique(totalTousComptesPrelevtTipTeleregt, totalMouvementDebiteur));
										break;
									case 503:
										totalTousComptesFluxImport = totalTousComptesFluxImport.add(calculeTotalRubriqueCompte(listHistoriqueCompte));
										fluxDebiteurs.setFluxImport(tauxParRubrique(totalTousComptesFluxImport, totalMouvementDebiteur));
										break;
									case 1:
										totalTousComptesEffetsDomicilies = totalTousComptesEffetsDomicilies.add(calculeTotalRubriqueCompte(listHistoriqueCompte));
										fluxDebiteurs.setEffetsDomicilies(tauxParRubrique(totalTousComptesEffetsDomicilies, totalMouvementDebiteur));
										break;
									case 2:
										totalTousComptesChequesEmis = totalTousComptesChequesEmis.add(calculeTotalRubriqueCompte(listHistoriqueCompte));
										fluxDebiteurs.setChequesEmis(tauxParRubrique(totalTousComptesChequesEmis, totalMouvementDebiteur));
										break;
									case 105:
										totalTousComptesRemisesCheques = totalTousComptesRemisesCheques.add(calculeTotalRubriqueCompte(listHistoriqueCompte));
										fluxCrediteurs.setRemisesCheques(tauxParRubrique(totalTousComptesRemisesCheques, totalMouvementCrediteur));
										break;
									case 106:
										totalTousComptesVrmtRecus = totalTousComptesVrmtRecus.add(calculeTotalRubriqueCompte(listHistoriqueCompte));
										fluxCrediteurs.setVrmtRecus(tauxParRubrique(totalTousComptesVrmtRecus, totalMouvementCrediteur));
										break;
									case 107:
										totalTousComptesRemisesPrlvtTipTelereglt = totalTousComptesRemisesPrlvtTipTelereglt.add(calculeTotalRubriqueCompte(listHistoriqueCompte));
										fluxCrediteurs.setRemisesPrlvtTipTelereglt(tauxParRubrique(totalTousComptesRemisesPrlvtTipTelereglt, totalMouvementCrediteur));
										break;
									case 108:
										totalTousComptesVrstEspeces = totalTousComptesVrstEspeces.add(calculeTotalRubriqueCompte(listHistoriqueCompte));
										fluxCrediteurs.setVrstEspeces(tauxParRubrique(totalTousComptesVrstEspeces, totalMouvementCrediteur));
										break;
									case 109:
										totalTousComptesRemisesCB = totalTousComptesRemisesCB.add(calculeTotalRubriqueCompte(listHistoriqueCompte));
										fluxCrediteurs.setRemisesCB(tauxParRubrique(totalTousComptesRemisesCB, totalMouvementCrediteur));
										break;
									case 603:
										totalTousComptesEffetsCessDaily = totalTousComptesEffetsCessDaily.add(calculeTotalRubriqueCompte(listHistoriqueCompte));
										fluxCrediteurs.setEffetsCessDaily(tauxParRubrique(totalTousComptesEffetsCessDaily, totalMouvementCrediteur));
										break;
									case 604:
										totalTousComptesFluxExport = totalTousComptesFluxExport.add(calculeTotalRubriqueCompte(listHistoriqueCompte));
										fluxCrediteurs.setFluxExport(tauxParRubrique(totalTousComptesFluxExport, totalMouvementCrediteur));
										break;
									default:
								}
							}
						}
					}	
					
					//
					if(totalMouvementDebiteur.compareTo(BigDecimal.ZERO) == 0 && totalMouvementCrediteur.compareTo(BigDecimal.ZERO) == 0) {
						flux.setAucunFlux(true);
					} else {
						fluxCrediteurs.setTotal(totalMouvementCrediteur);
						fluxDebiteurs.setTotal(totalMouvementDebiteur);
						initFlux(fluxCrediteurs, fluxDebiteurs);
						flux.setFluxCrediteurs(fluxCrediteurs);
						flux.setFluxDebiteurs(fluxDebiteurs);
						flux.setLibelleDateHistoriqueFlux(getLibelleDateHistorique());
					}	
					// Ajout du flux anunel pour afficher les courbes de variations 
					flux.setFluxAnnuel(fluxAnnuel);
					if(flux.getFluxAnnuel() != null){
						flux.getFluxAnnuel().get(0).setTypeFlux("CREDITEUR");
						flux.getFluxAnnuel().get(1).setTypeFlux("DEBITEUR");
					}
					logger.info("PersonneMoraleFluxDto recupererFlux(String listeCompteCourant) fin");
					return flux;
				}
				flux.setAucunFlux(true);
				logger.info("PersonneMoraleFluxDto recupererFlux(String listeCompteCourant) fin");
				return flux;
		} else {
			String errorMsg = responsePersonneMoraleFlux.readEntity(String.class);
			logger.error("Message de retour du service : '" + errorMsg + "' Code erreur : '"
					+ responsePersonneMoraleFlux.getStatus() + "' parametre : '" + currentContext.getAgence()
					+ "'");
			flux.setErreurService(Boolean.TRUE);
			logger.info("PersonneMoraleFluxDto recupererFlux(String listeCompteCourant) fin");
			return flux;
		}	
	}

	/**
	 * Méthode permet de calculer le taux par rubrique
	 * 
	 * @param identifiantRebruque
	 * @param historiqueFulxPM
	 * @param totaleMouvement
	 * @return
	 */
	public static String tauxParRubrique(BigDecimal totaleRubriqueToutCompte, BigDecimal totaleMouvement) {

		String tauxRubrique = "";

		if (totaleRubriqueToutCompte != null && totaleRubriqueToutCompte.compareTo(BigDecimal.ZERO) > 0) {
			tauxRubrique = (totaleRubriqueToutCompte.divide(totaleMouvement, 3, BigDecimal.ROUND_HALF_UP)
					.multiply(BigDecimal.valueOf(100)).setScale(1, BigDecimal.ROUND_HALF_UP)).toString();
		} else {
			tauxRubrique = "0";
		}

		return tauxRubrique;
	}

	private static BigDecimal calculeTotalRubriqueCompte(ListeHistoriqueFlux listHistoriqueCompte) {
		LocalDate now = LocalDate.now();
		BigDecimal totaleRubrique = Arrays
				.stream(listHistoriqueCompte.getMouvements()).filter(elem -> Period.between(now, DateUtils.convertToLocalDateViaInstant(elem.getDateReference())).getMonths() >= 1 || Period.between(now, DateUtils.convertToLocalDateViaInstant(elem.getDateReference())).getMonths() <=3 )
				.map(Mouvements::getOutRMntMvt).reduce(BigDecimal.ZERO, BigDecimal::add);
		if (totaleRubrique != null && totaleRubrique.compareTo(BigDecimal.ZERO) > 0) {
			return totaleRubrique;
		}
		return new BigDecimal(0);
	}

	/**
	 * Méthode permet de calculer le montant totale des mouvements par catégorie
	 * Catégorie "Crediteur" Catégorie "Débiteur"
	 * 
	 * @param categorieHistorique
	 * @param historiqueFulxPM
	 * @return
	 */
	public static BigDecimal totaleParCategorie(String categorieHistorique, ListeHistoriqueFlux[] historiqueFulxPM) {
		BigDecimal totale = BigDecimal.valueOf(0);
		Mouvements[] mouvements = null;
		List<ListeHistoriqueFlux> listeHistoriqueFluxCrediteur = new ArrayList<>();
		List<ListeHistoriqueFlux> listeHistoriqueFluxDebiteur = new ArrayList<>();
		List<String> listeRubriqueDebiteur = Arrays.asList("3", "5", "4", "503", "1", "2");
		List<String> listeRubriqueCrediteurs = Arrays.asList("105", "106", "107", "108", "109", "603", "604");
		if (categorieHistorique.equals("Debiteur")) {
			for (ListeHistoriqueFlux listHistoriqueCompte : historiqueFulxPM) {
				if (listHistoriqueCompte != null) {
					boolean idExists = listeRubriqueDebiteur.stream()
							.anyMatch(x -> x.equals(listHistoriqueCompte.getIdentifiantRubrique()));
					if (idExists) {
						listeHistoriqueFluxDebiteur.add(listHistoriqueCompte);
					}
				}
			}
			for (ListeHistoriqueFlux historiqueFlux : listeHistoriqueFluxDebiteur) {
				if (historiqueFlux != null) {
					mouvements = historiqueFlux.getMouvements();
					if (mouvements != null) {
						for (Mouvements mouvement : mouvements)
							totale = totale.add(mouvement.getOutRMntMvt());
					}
				}
			}
		} else if (categorieHistorique.equals("Crediteur")) {
			for (ListeHistoriqueFlux listHistoriqueCompte : historiqueFulxPM) {
				if (listHistoriqueCompte != null) {
					boolean idExists = listeRubriqueCrediteurs.stream()
							.anyMatch(x -> x.equals(listHistoriqueCompte.getIdentifiantRubrique()));
					if (idExists) {
						listeHistoriqueFluxCrediteur.add(listHistoriqueCompte);
					}
				}
			}
			for (ListeHistoriqueFlux historiqueFlux : listeHistoriqueFluxCrediteur) {
				mouvements = historiqueFlux.getMouvements();
				for (Mouvements mouvement : mouvements)
					totale = totale.add(mouvement.getOutRMntMvt());
			}
		}
		return totale;
	}

	/**
	 * Méthode permet d'initialiser touts les valeurs null à Zero pour éviter le
	 * problème de format côté front-end
	 * 
	 * @param fluxCrediteursDto
	 * @param fluxDebiteursDto
	 */
	public static void initFlux(FluxCrediteursDto fluxCrediteursDto, FluxDebiteursDto fluxDebiteursDto) {

		if (fluxCrediteursDto != null) {

			fluxCrediteursDto.setVrmtRecus(
					((fluxCrediteursDto.getVrmtRecus() != null) ? fluxCrediteursDto.getVrmtRecus() : "0"));
			fluxCrediteursDto.setRemisesCheques(
					((fluxCrediteursDto.getRemisesCheques() != null) ? fluxCrediteursDto.getRemisesCheques() : "0"));
			fluxCrediteursDto.setRemisesPrlvtTipTelereglt(((fluxCrediteursDto.getRemisesPrlvtTipTelereglt() != null)
					? fluxCrediteursDto.getRemisesPrlvtTipTelereglt() : "0"));
			fluxCrediteursDto.setVrstEspeces(
					((fluxCrediteursDto.getVrstEspeces() != null) ? fluxCrediteursDto.getVrstEspeces() : "0"));
			fluxCrediteursDto.setRemisesCB(
					((fluxCrediteursDto.getRemisesCB() != null) ? fluxCrediteursDto.getRemisesCB() : "0"));
			fluxCrediteursDto.setFluxExport(
					((fluxCrediteursDto.getFluxExport() != null) ? fluxCrediteursDto.getFluxExport() : "0"));
			fluxCrediteursDto.setEffetsCessDaily(
					((fluxCrediteursDto.getEffetsCessDaily() != null) ? fluxCrediteursDto.getEffetsCessDaily() : "0"));
		}
		if (fluxDebiteursDto != null) {
			fluxDebiteursDto.setChequesEmis(
					((fluxDebiteursDto.getChequesEmis() != null) ? fluxDebiteursDto.getChequesEmis() : "0"));
			fluxDebiteursDto.setEffetsDomicilies(
					((fluxDebiteursDto.getEffetsDomicilies() != null) ? fluxDebiteursDto.getEffetsDomicilies() : "0"));
			fluxDebiteursDto.setFluxImport(
					((fluxDebiteursDto.getFluxImport() != null) ? fluxDebiteursDto.getFluxImport() : "0"));
			fluxDebiteursDto.setPrelevtTipTeleregt(((fluxDebiteursDto.getPrelevtTipTeleregt() != null)
					? fluxDebiteursDto.getPrelevtTipTeleregt() : "0"));
			fluxDebiteursDto.setRetraitsAchatsCB(
					((fluxDebiteursDto.getRetraitsAchatsCB() != null) ? fluxDebiteursDto.getRetraitsAchatsCB() : "0"));
			fluxDebiteursDto.setVrmtEmisTaxes(
					((fluxDebiteursDto.getVrmtEmisTaxes() != null) ? fluxDebiteursDto.getVrmtEmisTaxes() : "0"));
		}
	}

	/**
	 * Construire la parametre listIdentifiantCompte pour passer à l'Url de
	 * service
	 * 
	 * @param listeIdentifaints
	 * @return
	 */
	public static String urlParamComptesCourants(String Identifiants) {

		String param = "";
		StringBuilder stringBuilderCompteCourant = new StringBuilder();
		if (Identifiants != null) {
			String[] listeIdentifiant = Identifiants.split(",");
			List<String> listeIdNonDoublon = new ArrayList<String>();
			for (String id : listeIdentifiant) {
				if (!listeIdNonDoublon.contains(id)) {
					listeIdNonDoublon.add(id);
				}
			}

			if (listeIdNonDoublon.isEmpty()) {
				param = stringBuilderCompteCourant.append("&listIdentifiantCompte=").toString();
			} else if (listeIdNonDoublon.size() < 2) {
				param = stringBuilderCompteCourant.append("&listIdentifiantCompte=").append(listeIdNonDoublon.get(0))
						.toString();
			} else {
				for (Object id : listeIdNonDoublon) {
					param = stringBuilderCompteCourant.append("&listIdentifiantCompte=").append(id).toString();
				}
			}
		}
		return param;
	}

	/**
	 * Libelle date historique des flux
	 * 
	 * @return
	 */
	public static String getLibelleDateHistorique() {

		final DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd/MM/yyyy");
		String dateDebutString = DateUtils
				.recupererDateDebutAndFinFluxToString(ApplicationConstants.DATE_DEBUT_HISTORIQUE_FLUX);
		String dateFinString = DateUtils
				.recupererDateDebutAndFinFluxToString(ApplicationConstants.DATE_FIN_HISTORIQUE_FLUX);

		LocalDate dateDebut = LocalDate.parse(dateDebutString, formatter);
		LocalDate dateFin = LocalDate.parse(dateFinString, formatter);

		StringBuilder libelleDate = new StringBuilder();

		libelleDate.append(DateUtils.getMonthFromInt(dateDebut.getMonthValue())).append(" à ")
				.append(DateUtils.getMonthFromInt(dateFin.getMonthValue())).append(" ").append(dateFin.getYear());

		return libelleDate.toString();
	}

	public void setServiceHelper(ServiceHelper serviceHelper) {
		this.serviceHelper = serviceHelper;
	}

}
