```
demo_cuant <- demo_esp %>%
  
  # Select and rename variables
  select (
    `Grupo` = group,
    `Edad` = q1_age,
    `Educacion` = q2_edyears,
    `Hermanos(as)` = q3_siblings,
    `Hijos (No.)` = q4_childnumb,
    `Salario Mensual` = q6_month,
    `Edad de Inicio` = q7_yrstart,
    `Tiempo de Consumo` = q7_tconsume
  ) %>% 
  
  #Find the descriptives
  group_by(Grupo) %>% 
  summarise_all(funs(mean,sd,median,min,max)) %>%
  
  #Move summary stats to columns
  gather(key, value, 2:36) %>%
  separate(key, into = c("variable", "stat"), sep="_") %>%

  
  spread(key = stat, value = value) %>% 

# Set order of summary statistics
select(Grupo, variable, mean, sd, median, min, max) %>% 

#Round all numeric variables to one decimal point
transmute(Grupo = Grupo, 
          variable = variable,
          mean = round(mean, 2),
          sd = round(sd, 2),
          median = round(median, 0),
          min = round(min, 0),
          max = round(max, 0))
  
d1 <-
demo_cuant %>%
  filter(Grupo == "Sham")

d2 <- 
  demo_cuant %>% 
  filter(Grupo == "Real")

demo_cuant_final <- d1 %>% 
  cbind(d2)

#write.table(demo_cuant_final, file="demo_cuant_grupos.txt", sep=",", quote = FALSE, row.names = FALSE)
```