public static void main(String[] args) {  
    try {  
        // 读取GeoJSON文件  
        String content = new String(Files.readAllBytes(Paths.get("F:\\XW\\项目相关\\缅甸\\线路\\线路\\机场-大使馆-总领馆.geojson")), StandardCharsets.UTF_8);  
  
        // 解析JSON  
        JSONObject geoJSON = new JSONObject(content);  
  
        // 获取特征数组  
        JSONArray features = geoJSON.getJSONArray("features");  
  
        int pointCount = 0;  
        List<String> routeSegments = new ArrayList<>(); // 存储分段点位数据  
        StringBuilder currentSegment = new StringBuilder(); // 当前分段  
        int maxPointsPerSegment = 2000; // 每段最多100个点位（可调整）  
  
        // 遍历特征  
        for (int i = 0; i < features.length(); i++) {  
            int count = 0;  
            JSONObject feature = features.getJSONObject(i);  
            JSONObject geometry = feature.getJSONObject("geometry");  
            JSONArray coordinates = (JSONArray) geometry.getJSONArray("coordinates");  
  
            // 遍历坐标点  
            for (int j = 0; j < coordinates.length(); j++) {  
                JSONArray jsonArray = coordinates.getJSONArray(j);  
                String position = ((BigDecimal) jsonArray.get(0)).setScale(Ac, RoundingMode.HALF_UP) + ","  
                        + ((BigDecimal) jsonArray.get(1)).setScale(Ac, RoundingMode.HALF_UP);  
  
                currentSegment.append(position).append(";");  
                pointCount++;  
                count++;  
  
                // 每 maxPointsPerSegment 个点位拆分成一个段  
                if (count % maxPointsPerSegment == 0) {  
                    routeSegments.add(currentSegment.toString());  
                    currentSegment = new StringBuilder(); // 重置当前分段  
                }  
            }  
  
            // 如果当前分段还有剩余点位，添加到列表  
            if (currentSegment.length() > 0) {  
                routeSegments.add(currentSegment.toString());  
                currentSegment = new StringBuilder();  
            }  
  
            System.out.println("部分点位：" + count);  
        }  
  
        // 输出所有分段点位  
        for (String segment : routeSegments) {  
            System.out.println(segment);  
        }  
  
        System.out.println("一共点位：" + pointCount);  
    } catch (Exception e) {  
        e.printStackTrace();  
    }  
}