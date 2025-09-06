package com.github.Nickii022224;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.chrome.ChromeOptions;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.WebDriverWait;
import org.openqa.selenium.JavascriptExecutor;

import com.google.auth.oauth2.GoogleCredentials;

import java.io.FileInputStream;
import java.io.IOException;
import java.time.Duration;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.Set;
import java.util.HashSet;
import java.util.ArrayList;

import org.openqa.selenium.OutputType;
import org.openqa.selenium.TakesScreenshot;

import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.nio.file.StandardCopyOption;
import java.io.File;

public class Trial1 {
    public static void main(String[] args) {
        // ✅ Set ChromeDriver path
        System.setProperty("webdriver.chrome.driver",
                "C:\\Users\\U S E R - P C\\Downloads\\chromedriver-win64\\chromedriver-win64\\chromedriver\\chromedriver.exe");

        // ✅ Use a dedicated Selenium Chrome profile (separate from your real Chrome)
        ChromeOptions options = new ChromeOptions();
        options.addArguments("user-data-dir=C:/Users/U S E R - P C/AppData/Local/Google/Chrome/SeleniumProfile");
        options.addArguments("profile-directory=Default");

        // Stability flags
        options.addArguments("--remote-allow-origins=*");
        options.addArguments("--disable-blink-features=AutomationControlled");
        options.addArguments("--remote-debugging-port=9222");
        options.setExperimentalOption("excludeSwitches", new String[]{"enable-automation"});
        options.setExperimentalOption("useAutomationExtension", false);

        WebDriver driver = new ChromeDriver(options);
        WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(60));

        try {
            // 🔑 Step 1: Load service account JSON and get an access token
            GoogleCredentials credentials = GoogleCredentials
                    .fromStream(new FileInputStream("C:/Users/U S E R - P C/Downloads/weave-automation-test-b054a46f9c8f.json"))
                    .createScoped("https://www.googleapis.com/auth/cloud-platform");

            String accessToken = credentials.refreshAccessToken().getTokenValue();
            System.out.println("✅ Access Token Retrieved: " + accessToken);

            // 🔑 Step 2: Open the app using token
            String url = "https://develop.weave.gl?access_token=" + accessToken;
            driver.get(url);

            System.out.println("✅ Trying to access with service account token...");

            // 🔑 Step 3: Wait for page title
            wait.until(ExpectedConditions.titleContains("Weave - Now in early pilot"));

            // 🔑 Step 4: Go to garments catalog
            driver.get("https://develop.weave.gl/catalog/garments");
            wait.until(ExpectedConditions.titleContains("Weave - Now in early pilot"));

            System.out.println("✅ Navigation complete, title: " + driver.getTitle());

            // 🔍 Step 5: Count garments (text element showing "259 items")
            try {
                wait.until(ExpectedConditions.visibilityOfElementLocated(By.cssSelector("div.sc-dZxRDy.ihSNZz")));
                WebElement garmentCount = driver.findElement(By.cssSelector("div.sc-dZxRDy.ihSNZz"));
                System.out.println("👕 Total garments available (from counter): " + garmentCount.getText());
            } catch (Exception e) {
                System.out.println("⚠️ Could not find garments count element.");
            }
            // 🔍 Step 6: Test garments row by row (virtualized grid) with screenshots
            try {
                int testedCount = 0;
                int totalTarget = 266;

                // create screenshots folder on Desktop
                File screenshotDir = new File("C:/Users/U S E R - P C/Desktop/screenshots");
                if (!screenshotDir.exists()) {
                    screenshotDir.mkdirs();
                }
                System.out.println("📂 Screenshots will be saved to: " + screenshotDir.getAbsolutePath());

                // wait for garments to load
                wait.until(ExpectedConditions.visibilityOfElementLocated(By.cssSelector("img.loaded")));

                // get row height from first garment
                WebElement firstGarment = driver.findElement(By.cssSelector("img.loaded"));
                int rowHeight = firstGarment.getSize().getHeight() + 20; // padding buffer

                JavascriptExecutor js = (JavascriptExecutor) driver;

                while (testedCount < totalTarget) {
                    // get visible garments in the current viewport
                    List<WebElement> garments = driver.findElements(By.cssSelector("img.loaded"));

                    // group by Y position (rows)
                    Map<Integer, List<WebElement>> rows = new TreeMap<>();
                    for (WebElement g : garments) {
                        int y = g.getLocation().getY();
                        int rowKey = (y / rowHeight);
                        rows.computeIfAbsent(rowKey, k -> new ArrayList<>()).add(g);
                    }

                    // process rows
                    for (List<WebElement> row : rows.values()) {
                        for (WebElement garment : row) {
                            if (testedCount >= totalTarget) break;

                            try {
                                // scroll into view
                                js.executeScript("arguments[0].scrollIntoView(true);", garment);
                                Thread.sleep(300);

                                // click garment
                                garment.click();

                                // wait for garment name to appear
                                WebElement garmentNameEl = wait.until(
                                    ExpectedConditions.visibilityOfElementLocated(
                                        By.cssSelector("div.sc-eFRcpv.cWEQBt")
                                    )
                                );

                                String garmentName = garmentNameEl.getText();
                                testedCount++;
                                System.out.println("👕 Garment " + testedCount + ": " + garmentName);

                                // ✅ wait 15s to ensure garment fully loads
                                Thread.sleep(15000);

                                // take screenshot
                                File screenshot = ((TakesScreenshot) driver).getScreenshotAs(OutputType.FILE);
                                File destFile = new File(screenshotDir, "garment_" + testedCount + ".png");
                                Files.copy(screenshot.toPath(), destFile.toPath());
                                System.out.println("📸 Screenshot saved: " + destFile.getAbsolutePath());

                                // go back
                                driver.navigate().back();
                                wait.until(ExpectedConditions.visibilityOfElementLocated(By.cssSelector("img.loaded")));

                            } catch (Exception e) {
                                System.out.println("⚠️ Error with garment " + (testedCount + 1) + ": " + e.getMessage());
                            }
                        }

                        if (testedCount >= totalTarget) break;

                        // scroll down by one row
                        js.executeScript("window.scrollBy(0, arguments[0]);", rowHeight);
                        Thread.sleep(600);
                    }
                }

                System.out.println("✅ Finished. Total garments tested: " + testedCount);

            } catch (Exception e) {
                System.out.println("⚠️ Could not loop through garments: " + e.getMessage());
            }

        } catch (IOException e) {
            e.printStackTrace();
        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            // driver.quit();  // keep open if you want to inspect
        }
    }
}
