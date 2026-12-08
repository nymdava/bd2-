#include <stdio.h>
#include <string.h>

struct weather_in_winter {
	double temperature;
	double windspeed;
	char date[20];
	char note[300];
};
double most_windy_day(struct weather_in_winter a[], int n);
int coldest_day (struct weather_in_winter a[], int n);
double avg_temp (struct weather_in_winter a[], int n);
void search_date (struct weather_in_winter a[], int n);
void return_every_input (struct weather_in_winter a[], int n);
void sort_by_temp(struct weather_in_winter a[], int n);

int main(void) {
    int n = 7;
    int choice;
    char d[20];
	struct weather_in_winter days[10] ={
	  {-18.5, 4.2, "2026-12-01", "Huiten salhitai"},
        {-22.0, 7.8, "2026-12-02", "Shuurgatai"},
        {-15.2, 2.5, "2026-12-03", "Narlag zuulun salhitai"},
        {-25.4, 6.1, "2026-12-04", "Mash huiten bas salhitai"},
        {-19.8, 3.9, "2026-12-05", "Huiten, salhi gaigu"},
        {-21.3, 5.4, "2026-12-06", "Huchteidu salhitai"},
        {-17.6, 3.1, "2026-12-07", "Huitevter salhu gaigu"}
};
while(choice!=0) {
        printf("1. Most windy day\n");
        printf("2. Average temperature\n");
        printf("3. Coldest day\n");
        printf("4. Search by date\n");
        printf("5. Show all inputs\n");
        printf("6. Sort by temperature\n");
        printf("Enter a number between 1 to 6: ");
    scanf("%d", &choice);
   
	 if (choice<1 || choice>6) {
	 printf("Iim songolt baihguii");
	 return 0;
}
	switch (choice) {
        case 1:
            printf("Max_windspeed: %.1f\n", most_windy_day(days,n));
            break;
        case 2:
            printf("Avg_temp: %.1f\n", avg_temp(days, n));
            break;
        case 3:
            printf("coldest_day: %d\n", coldest_day(days, n));
            break;
        case 4:
            printf("Ognoo oruulna uu 2026-12-01 to 2026-12-07: ");
            search_date(days,n);
            break;
        case 5:
            return_every_input(days, n);
            break;
        case 6: 
            sort_by_temp(days,n);
            break;
        default:
            printf("Iim songolt algaa\n");
            break;
  }      
    return 0;
} 
}
double most_windy_day(struct weather_in_winter a[], int n) {
    double max_wind=a[0].windspeed;
    double val;

    FILE *p=fopen("weather_data.txt","r");
    if(p!=NULL) {
        while (fscanf(p,"%lf",&val)==1) {
            if (val>max_wind) {
                max_wind=val;
            }
        }
        fclose(p);
    }
    for(int i=0; i<n; i++) {
        if (a[i].windspeed>max_wind) {
            max_wind=a[i].windspeed;
        }
    }

    return max_wind;
}
    double avg_temp(struct weather_in_winter a[], int n) {
    double sum=0;
    for (int i=0; i<n; i++) {
        sum+=a[i].temperature;
    }  return sum/n;
}
    

    int coldest_day(struct weather_in_winter a[], int n) {
        int min_index=0;
        for (int i=0; i<n; i++) {
            if (a[i].temperature < a[min_index].temperature) 
                min_index=i;
        } return min_index;
    }
    
    void search_date(struct weather_in_winter a[], int n) {
        char key[20];
        int found=0;
        printf("Ognoo: ");
        scanf("%s",key);
        for (int i=0; i<n; i++) {
            if (strcmp(a[i].date, key)==0) {
            printf("Temp: %.1f  Wind: %.1f  Note: %s\n", a[i].temperature, a[i].windspeed, a[i].note);
                found=1;
            }
        }
            if(!found) {
                printf("Ene udriin weather burtgegdeegui baina\n");
        }
    }
    void return_every_input(struct weather_in_winter a[], int n) {
        if (n<=0) return;
        return_every_input(a,n-1);
        printf("%d %s %.1f %.1f %s\n", n, a[n-1].date, a[n-1].temperature, a[n-1].windspeed, a[n-1].note);
}
        
 void sort_by_temp(struct weather_in_winter a[], int n) {
     for (int i=0; i<n; i++) 
     for (int j=0; j<n-1; j++)  
         if (a[j].temperature>a[j+1].temperature) {
             struct weather_in_winter t=a[j];
             a[j]=a[j+1];
             a[j+1]=t;
         }
for (int i = 0; i < n; i++) {
        printf("%d %.1f\n", i + 1, a[i].temperature);
    } printf("Sorted by bottom to top");
 }   


