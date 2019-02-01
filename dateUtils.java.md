package com.socgen.digital.agence.vision.utils;

import java.time.Instant;
import java.time.LocalDate;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;
import java.util.Calendar;
import java.util.Date;

import com.socgen.digital.agence.vision.service.PersonneMoraleFluxService;
import com.socgen.logger.DgaLogger;

public class DateUtils {
	
	private DateUtils(){}

	private static final DgaLogger logger = DgaLogger.create(PersonneMoraleFluxService.class);
	public static final String DATE_DEBUT_HISTORIQUE_FLUX = "DateDebutHistorique";
	public static final String DATE_FIN_HISTORIQUE_FLUX = "DateFinHistorique";
	private static final String DATE_FORMAT = "dd/MM/yyyy";
	private static final DateTimeFormatter dateFormatPattern = DateTimeFormatter.ofPattern(DATE_FORMAT);
	
	/**
	 * Méthode permet de recuperer la date de jour - 3 mois en format jj/mm/aaaa
	 * && permet de recuperer la date de jour en format jj/mm/aaaa
	 * exemple : 27/04/2018 --> 01/01/2018  : date de début
	 * exemple : 27/04/2018 --> 31/03/2018  : date de fin
	 * @return
	 */
	public static String recupererDateDebutAndFinFluxToString (String param) {
		
		String localDateTime = "";
		ZoneId defaultZoneId = ZoneId.systemDefault();
		Calendar cal = Calendar.getInstance();

		if (DATE_DEBUT_HISTORIQUE_FLUX.equals(param)) {
		    cal.set(Calendar.DAY_OF_MONTH, cal.getMinimum(Calendar.DAY_OF_MONTH));
	        Instant instant = cal.toInstant();
		    localDateTime = dateFormatPattern.format(instant.atZone(defaultZoneId).toLocalDateTime().minusMonths(3));
		 } else if (DATE_FIN_HISTORIQUE_FLUX.equals(param)){
			cal.set(Calendar.DAY_OF_MONTH, cal.getActualMaximum(Calendar.DAY_OF_MONTH));
			Instant instant = cal.toInstant();
			localDateTime = dateFormatPattern.format(instant.atZone(defaultZoneId).toLocalDateTime().minusMonths(1));
		 }

		return localDateTime;
	}
	
	public static String recupererDateDebutAndFinFluxAnnuelToString (String param) {
		
		String localDateTime = "";
		ZoneId defaultZoneId = ZoneId.systemDefault();
		Calendar cal = Calendar.getInstance();

		if (DATE_DEBUT_HISTORIQUE_FLUX.equals(param)) {
		    cal.set(Calendar.DAY_OF_MONTH, cal.getMinimum(Calendar.DAY_OF_MONTH));
	        Instant instant = cal.toInstant();
		    localDateTime = dateFormatPattern.format(instant.atZone(defaultZoneId).toLocalDateTime().minusMonths(12));
		 } else if (DATE_FIN_HISTORIQUE_FLUX.equals(param)){
			cal.set(Calendar.DAY_OF_MONTH, cal.getActualMaximum(Calendar.DAY_OF_MONTH));
			Instant instant = cal.toInstant();
			localDateTime = dateFormatPattern.format(instant.atZone(defaultZoneId).toLocalDateTime().minusMonths(1));
		 }

		return localDateTime;
	}
	public static LocalDate convertToLocalDateViaInstant(Date dateToConvert) {
	    return dateToConvert.toInstant()
	      .atZone(ZoneId.systemDefault())
	      .toLocalDate();
	}
	/**
	 * Recuperer la lébille de mois
	 * @param month
	 * @return
	 */
	public static String getMonthFromInt(int month){
		String monthString = "";
		
		switch (month) {
		case 1:
			monthString = "Janvier";
			break;
		
		case 2:
			monthString = "Février";
			break;
		
		case 3:
			monthString = "Mars";
			break;
		
		case 4:
			monthString = "Avril";
			break;
		
		case 5:
			monthString = "Mai";
			break;
		
		case 6:
			monthString = "Juin";
			break;
		
		case 7:
			monthString = "Juillet";
			break;
		
		case 8:
			monthString = "Août";
			break;
		
		case 9:
			monthString = "Septembre";
			break;
		
		case 10:
			monthString = "Octobre";
			break;
		
		case 11:
			monthString = "Novembre";
			break;
		
		case 12:
			monthString = "Décembre";
			break;
		
		default: 
			logger.error("Erreur au niveau de la méthode getMonthFromInt le paramatre d'entre ne corresponds pas à un mois");
		break;
		}
		return monthString;
	}
}
