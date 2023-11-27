If you want to send a raw query to solr while using the standard interface for handling results, it's easy to do with "adjust_solr_params":

    result_ids = Track.search_ids do
      adjust_solr_params do |params|
        params[:fq] = ["type:Track", "era_name_s:1970's AND (genre_name_s:Country OR genre_name_s:Rock) AND (mood_name_s:Mellow OR tempo_name_s:Medium)"]
      end
    end

If you do a search like this you are responsible for building all aspects of your search query.  An alternate hybrid approach is to simply add to the existing query:

    result_ids = Track.search_ids do
      with(:enabled, true)
      adjust_solr_params do |params|
        params[:fq][1] = "(#{params[:fq][1]}) AND era_name_s:1970's AND (genre_name_s:Country OR genre_name_s:Rock) AND (mood_name_s:Mellow OR tempo_name_s:Medium)"
      end
    end